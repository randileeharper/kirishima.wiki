# Ledger Microservice - Design & Implementation Documentation

## Overview

Ledger is the authoritative microservice responsible for storing all conversations (except persistent memories) within the LLM microservice architecture. It maintains the full, rolling buffer of conversation messages across multiple platforms (OpenWebUI, iMessage, Discord, Email, etc.) with consistent state and contextual summaries.

Ledger provides the canonical version of all conversation data, enabling seamless cross-platform conversation continuity and supporting features like message edits and regenerations.

## Responsibilities

- Store and manage full conversation histories as ordered message buffers.
- Assign and maintain stable UUIDs for each message internally.
- Detect and apply updates to conversation buffers upon receiving new conversation snapshots.
- Manage conversation truncation or extension based on incoming data.
- Store and manage conversation summaries separately to support semantic search.
- Serve as the sole authoritative source of conversation data for downstream services (e.g., Proxy).

## Architectural Principles

- **Brain is pure orchestration**:  
  Brain delegates storing, diffing, UUID assignment, and updating conversation state logic to Ledger. Brain simply passes full conversation snapshots to Ledger and retrieves the updated canonical conversation in return.

- **Single source of truth**:  
  Ledger holds the authoritative conversation buffer. All other services read conversation data from Ledger.

- **Stable message identity via UUIDs**:  
  Ledger generates UUIDs on first message storage or when a message changes, enabling reliable referencing and updates.

- **Position-based diffing algorithm**:  
  Ledger compares incoming conversation snapshots to stored messages by position and content to detect updates or unchanged lines efficiently.

## Ledger API Design

### `sync_and_get_conversation(conversation_id: str, new_messages: List[MessageWithoutUUID]) -> List[MessageWithUUID]`

- **Input**  
  - `conversation_id`: Unique internal identifier for the conversation.  
  - `new_messages`: Full conversation snapshot as an ordered list of messages, each containing:
    - `role`: one of `"user" | "assistant" | "system"`,  
    - `content`: message text,  
    - `timestamp`: ISO or epoch timestamp (optional but recommended).

- **Behavior**  
  - Fetches the currently stored messages for the conversation from persistent storage.  
  - Positionally compares each incoming message with the stored message:  
    - If role and content match, keeps the stored message and its UUID.  
    - If changed or newly appended message, assigns a new UUID and replaces or appends it.  
  - Truncates stored messages if the new snapshot is shorter than stored.  
  - Saves the updated conversation atomically.

- **Output**  
  Returns the updated, authoritative conversation message list including assigned UUIDs and all original message fields.

## Internal Sync Logic (Pseudocode)

```python
def sync_and_get_conversation(conversation_id, new_messages):
    stored_messages = get_stored_messages(conversation_id)  # Messages with UUIDs
    
    updated = []

    for i, new_msg in enumerate(new_messages):
        if i < len(stored_messages):
            stored_msg = stored_messages[i]
            if stored_msg.role == new_msg.role and stored_msg.content == new_msg.content:
                updated.append(stored_msg)  # keep existing UUID
            else:
                updated.append(create_new_message(new_msg))  # assign new UUID
        else:
            updated.append(create_new_message(new_msg))  # append new messages with UUID

    # Truncate messages beyond new length
    # Replace stored messages atomically
    save_updated_conversation(conversation_id, updated)

    return updated
```

*Note:* `create_new_message()` generates a new UUID and constructs the full internal message object.

## Integration with Brain Service

- Brain forwards the full updated conversation snapshot to Ledger via the `sync_and_get_conversation()` call.  
- Brain receives the updated message list with UUIDs from Ledger.  
- Brain then passes this canonical conversation to the Proxy service for prompt construction and LLM queries.  
- Brain contains no message state management or diffing logic itself.

## Backend Storage Recommendations

### SQLite (or equivalent relational DB) for full conversation storage

- Stores the full message buffers keyed by conversation ID with UUID, role, content, timestamp, and metadata.  
- Provides ACID compliance for transactional updates and ordered querying.  
- Simple to maintain, backup, and migrate.

### ChromaDB (vector database) for semantic summaries

- Stores generated conversation summaries and embeddings for semantic search and memory retrieval.  
- Supports efficient vector similarity queries to find relevant historical context.  
- Operates separately from the full message buffer storage.

### Workflow

- Ledger stores all raw messages in SQLite.  
- Upon summarization triggers or periodic intervals, Ledger generates conversation summaries and uploads embeddings to ChromaDB.  
- Brain combines data from Ledger and ChromaDB when assembling LLM prompts.

## Design Decisions & Rationale

| Design Choice                      | Reasoning                                                                                   |
|----------------------------------|---------------------------------------------------------------------------------------------|
| Offload conversation management from Brain to Ledger  | Keeps Brain clean, focused on orchestration only, easier maintenance and scaling             |
| Diff-by-position with content equality matching      | OpenAI protocol sends conversation as arrays without UUIDs; position is a natural matching  |
| Assign UUIDs internally in Ledger                     | Enables stable message references across services and updates                              |
| Single API call for sync and fetch                    | Simplifies orchestration, guarantees canonical state is returned for downstream consumption |
| SQLite for raw message storage                         | Lightweight, transactional, great for ordered message buffers                             |
| ChromaDB for semantic summaries and memories          | Optimized for vector search, crucial for advanced context retrieval                        |

## Future Considerations

- Add event hooks in Ledger for notifying other services on conversation updates.  
- Implement partial patches vs full replace optimization once base logic is stable.  
- Extend Ledger API for conversation deletion, message updates, and paginated querying.  
- Expand multi-platform adapters to use the same Ledger sync logic as OpenWebUI.

## Summary

Ledger is the foundational microservice for conversation state management in your LLM ecosystem, providing:

- Reliable, consistent, and centralized storage for all conversations.  
- Stable identity for messages via UUIDs.  
- Efficient update logic compatible with OpenAI protocol limitations.  
- Clear separation of concerns allowing Brain to remain stateless orchestrator.  
- Integration-friendly APIs supporting all platform adapters and downstream services.