```markdown
# Ledger Microservice

**The Ledger service is your single source of truth for every conversation turn across all platforms.** It ingests full “snapshots” of each chat from OpenWebUI, iMessage, Discord, Email, etc., and internally decides whether each message is truly new, an edit, or a delete—then hands back a canonical, UUID‑stamped buffer for downstream services.

---

## 🚀 High‑Level API

### `POST /ledger/{conversation_id}/sync`

- **Payload**  
  ```json
  {
    "platform":   "openwebui" | "discord" | "imessage" | "email" | …,
    "snapshot": [
      { "role": "user"|"assistant"|"system",
        "content": "…raw message text…",
        "platform_msg_id": "<native ID>" | null
      },
      …
    ]
  }
  ```
- **Behavior**  
  1. Load the stored buffer for `conversation_id`.  
  2. Diff `stored[]` vs. `snapshot[]`:
     - If message index ≥ stored length → **append**.  
     - If snapshot shorter → **delete** extra stored messages.  
     - Else if `platform_msg_id` exists in both and content changed → **edit**.  
     - Else if no ID fallback → compare by `stored[i].content != snapshot[i].content` → **edit**.  
  3. Apply all ops (append, edit, delete) in a single DB transaction.  
     - **append**: generate `msg_id` (UUID), store role/content/platform/platform_msg_id/timestamp.  
     - **edit**: update `content` of the existing `msg_id`.  
     - **delete**: mark or remove obsolete rows.  
  4. Return the refreshed, authoritative buffer:
     ```json
     {
       "messages": [
         { "msg_id":"…", "role":"user",      "content":"…", "platform":"openwebui",  "platform_msg_id":null },
         { "msg_id":"…", "role":"assistant", "content":"…", "platform":"openwebui",  "platform_msg_id":null },
         …
       ]
     }
     ```

---

## 🔍 Internal Diff Pseudocode

```python
def sync(conversation_id: str, platform: str, snapshot: List[RawMsg]) -> List[CanonicalMsg]:
    stored = db.fetch_all(conversation_id)        # List[CanonicalMsg]
    ops = []                                      # (kind, index_or_msg_id, payload)

    # 1. Generate delete/append/edit ops
    max_len = max(len(stored), len(snapshot))
    for i in range(max_len):
        if   i >= len(snapshot):
            ops.append(("delete", stored[i].msg_id, None))

        elif i >= len(stored):
            ops.append(("append", i, snapshot[i]))

        else:
            old = stored[i]
            new = snapshot[i]
            if old.platform_msg_id and new.platform_msg_id == old.platform_msg_id:
                if old.content != new.content:
                    ops.append(("edit", old.msg_id, new.content))
            elif old.content != new.content:
                # fallback position‑based edit
                ops.append(("edit", old.msg_id, new.content))
            # otherwise: unchanged

    # 2. Apply ops transactionally
    with db.transaction():
        for op in ops:
            kind, key, payload = op
            if kind == "append":
                raw = payload  # RawMsg(role, content, platform_msg_id)
                db.insert_message(conversation_id, role=raw.role,
                                  content=raw.content, platform=platform,
                                  platform_msg_id=raw.platform_msg_id)
            elif kind == "edit":
                db.update_content(message_id=key, new_content=payload)
            elif kind == "delete":
                db.delete_message(message_id=key)

    # 3. Return fresh canonical buffer
    return db.fetch_all(conversation_id)
```

---

## 🏗️ Step‑by‑Step Implementation Guide

Below is an outline of tasks you can hand off to GitHub Copilot or another dev assistant—one high‑level chunk at a time.

1. **Define your database schema**  
   - Table: `messages`  
     - `msg_id` UUID PRIMARY KEY  
     - `conversation_id` TEXT  
     - `platform` TEXT  
     - `platform_msg_id` TEXT NULLABLE  
     - `role` TEXT  
     - `content` TEXT  
     - `created_at` TIMESTAMP DEFAULT now()  
     - `updated_at` TIMESTAMP  
     - `deleted` BOOLEAN DEFAULT FALSE  

2. **Wire up your FastAPI endpoint**  
   - `POST /ledger/{conversation_id}/sync`  
   - Request model: `platform: str`, `snapshot: List[RawMessage]`  
   - Response model: `List[CanonicalMessage]`  

3. **Implement storage layer**  
   - `fetch_all(conversation_id)` → loads *ordered* list of `CanonicalMessage`  
   - `insert_message(...)`, `update_content(...)`, `delete_message(...)`  
   - Wrap in a transactional context.  

4. **Write the diff engine**  
   - Iterate positions `0…max_len-1`.  
   - Emit ops: append / edit / delete.  
   - Honor `platform_msg_id` match when present; fallback to `content` match.  

5. **Apply ops in transaction**  
   - Bulk apply each append / edit / delete.  
   - Update `updated_at` on edits.  
   - Soft‑delete or hard‑delete rows as your retention policy requires.  

6. **Return canonical buffer**  
   - Fetch fresh messages (excluding `deleted`) ordered by insertion sequence.  
   - Serialize as JSON with fields: `msg_id, role, content, platform, platform_msg_id, created_at, updated_at`.

7. **Write integration tests**  
   - 📌 New user turn → buffer length increments, new `msg_id`.  
   - 📌 Regenerate (assistant content changed, same snapshot length) → buffer length unchanged, last `msg_id` updated.  
   - 📌 Manual edit (change content in middle index) → that index’s `msg_id` stays the same, content updated.  
   - 📌 Snapshot shorter (simulating a delete) → buffer length decreases, correct rows marked deleted.  

8. **Hook into Brain**  
   - Replace Brain’s “snapshot diff” logic:  
     ```python
     canonical = await ledger_client.sync(conversation_id, platform, incoming_snapshot)
     ```
   - Brain simply forwards the OpenWebUI (or Discord/iMessage) snapshot to Ledger and consumes back the canonical buffer for intents, memory lookup, prompt construction, etc.

9. **Add platform‑native ID support for other adapters**  
   - For Discord webhook payloads: extract `event.message.id` → pass as `platform_msg_id`.  
   - For iMessage via BlueBubbles: use the iMessage GUID.  
   - For Email: use the Message‑ID header.  

10. **Document & deploy**  
    - Update your architecture wiki with this page.  
    - Containerize Ledger as its own FastAPI service.  
    - Add to `docker-compose.yml` and wire in the network.  
    - Monitor metrics: # of ops/sec, avg sync latency, TX rollback rates.

---

## 🗺️ Architecture Diagram (Mermaid)

```mermaid
flowchart LR
  U[user] -->|OpenWebUI| API[api service]
  API --> B[brain]
  B -->|snapshot| L[ledger:/sync]
  L -->|canonical buffer| B
  B --> I[intents]
  I --> M[chromaDB]
  B --> P[proxy]
  P --> LLM[Ollama]
  LLM --> P --> B --> API --> U
```

---

### 👍 Next Steps

- **Event hooks**: Extend Ledger to emit Kafka/RabbitMQ events on edits/deletes for auditing.  
- **Partial sync**: Explore patch‑style diffs rather than full‑snapshot to reduce payload size.  
- **Summary service**: Trigger semantic summarization jobs on large buffers and store in ChromaDB embeddings.

---