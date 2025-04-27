
## High‑Level Architecture

- **SQLite (Buffer)**  
  - Table `messages` (as we defined) for raw chat turns.  

- **ChromaDB (Summaries)**  
  - Stores embeddings and summary texts, keyed by `conversation_id` + `summary_id`.  

- **Ledger Service**  
  - Exposes both Buffer and Summary endpoints over one FastAPI app  
  - Internally fans out: SQLite for buffer ops, ChromaDB for summary ops  

## Endpoint List

### User-buffer (1-on-1)

| Method | Path                                         | Payload model (Body / Query) | Response model               | 
|--------|----------------------------------------------|------------------------------|------------------------------|
| POST   | `/ledger/user/{user_id}/sync`                | `List[RawUserMessage]`       | `List[CanonicalUserMessage]` |
| GET    | `/ledger/user/{user_id}/messages`            | —                            | `List[CanonicalUserMessage]` |
| DELETE | `/ledger/user/{user_id}/before/{message_id}` | —                            | `DeleteSummary`              |
| DELETE | `/ledger/user/{user_id}`                     | —                            | `DeleteSummary`              |

### Conversation‑buffer (Discord)

| Method | Path                                                         | Payload model (Body / Query)   | Response model | 
|--------|--------------------------------------------------------------|--------------------------------|----------------------------------|
| POST   | `/ledger/conversation/{conversation_id}/sync`                | `List[RawConversationMessage]` | `List[CanonicalConversationMessage]` |
| GET    | `/ledger/conversation/{conversation_id}/messages`            | —                              | `List[CanonicalConversationMessage]` |
| DELETE | `/ledger/conversation/{conversation_id}/before/{message_id}` | —                              | `DeleteSummary`                  |
| DELETE | `/ledger/conversation/{conversation_id}`                     | —                              | `DeleteSummary`                  |

### User‑summaries (token‑based compression)

| Method | Path                                      | Payload model (Body / Query) | Response model          | 
|--------|-------------------------------------------|------------------------------|-------------------------|
| GET    | `/summaries/user/{user_id}?limit=&level=` | —                            | `UserSummaryList`       |
| DELETE | `/summaries/user/{user_id}`               | `DeleteRequest`              | `DeleteSummary`         |
| POST   | `/summaries/user/{user_id}/create`        | —                            | `{"status": ...} (201)` |

### Conversation‑summaries (time‑based)

| Method | Path                                                       | Payload model (Body / Query) | Response model           | 
|--------|------------------------------------------------------------|------------------------------|--------------------------|
| GET    | `/summaries/conversation/{conversation_id}`                | `?period=(daily or weekly)`  |                          |
| POST   | `/summaries/conversation/{conversation_id}/daily/create`   | —                            | `{ "status": ...} (201)` |
| POST   | `/summaries/conversation/{conversation_id}/weekly/create`  | —                            | `{ "status": ...} (201)` |
| POST   | `/summaries/conversation/{conversation_id}/monthly/create` | —                            | `{ "status": ...} (201)` |


### Query‑string options
- `limit` — positive int caps number of summaries/messages returned.
- `level` — user‑summary compression level (1…N)
- `period` — `daily`, `weekly`, or `monthly` for conversation summaries.

## Suggested Data Models

### Buffers

#### 1‑on‑1 message buffer

```sql
CREATE TABLE IF NOT EXISTS user_messages (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id         TEXT    NOT NULL,
    platform        TEXT    NOT NULL,
    platform_msg_id TEXT,
    role            TEXT    NOT NULL CHECK (role IN ('user','assistant','system')),
    content         TEXT    NOT NULL,
    created_at      DATETIME NOT NULL DEFAULT (STRFTIME('%Y-%m-%d %H:%M:%f','now')),
    updated_at      DATETIME NOT NULL DEFAULT (STRFTIME('%Y-%m-%d %H:%M:%f','now'))
);
CREATE INDEX IF NOT EXISTS idx_user_msgs_order
    ON user_messages(user_id, id);
```

#### Group‑chat buffer (Discord channels)

```sql
CREATE TABLE IF NOT EXISTS conversation_messages (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    conversation_id TEXT    NOT NULL,
    platform        TEXT    NOT NULL,
    role            TEXT    NOT NULL CHECK (role IN ('user','assistant','system')),
    content         TEXT    NOT NULL,
    created_at      DATETIME NOT NULL DEFAULT (STRFTIME('%Y-%m-%d %H:%M:%f','now')),
    updated_at      DATETIME NOT NULL DEFAULT (STRFTIME('%Y-%m-%d %H:%M:%f','now'))
);
CREATE INDEX IF NOT EXISTS idx_convo_msgs_order
    ON conversation_messages(conversation_id, id);
```

### Summaries

This will eventually be moved to chromadb for semantic search - this is temporary.

#### User‑level summaries (multi‑level compression)

```sql
CREATE TABLE IF NOT EXISTS user_summaries (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id             TEXT    NOT NULL,
    content             TEXT    NOT NULL,
    level               INTEGER NOT NULL,   -- 1, 2, 3, …
    timestamp_begin     TEXT    NOT NULL,
    timestamp_end       TEXT    NOT NULL,
    timestamp_summarized TEXT   NOT NULL DEFAULT (STRFTIME('%Y-%m-%d %H:%M:%f','now'))
);
CREATE INDEX IF NOT EXISTS idx_user_summaries_level
    ON user_summaries(user_id, level, id);
```

#### Conversation summaries (daily → weekly → monthly)

```sql
CREATE TABLE IF NOT EXISTS conversation_summaries (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    conversation_id     TEXT    NOT NULL,
    content             TEXT    NOT NULL,
    period              TEXT    NOT NULL CHECK (period IN ('daily','weekly','monthly')),
    timestamp_begin     TEXT    NOT NULL,
    timestamp_end       TEXT    NOT NULL,
    timestamp_summarized TEXT   NOT NULL DEFAULT (STRFTIME('%Y-%m-%d %H:%M:%f','now'))
);
CREATE INDEX IF NOT EXISTS idx_conv_summaries_period
    ON conversation_summaries(conversation_id, period, id);
```

# Kirishima: Summary and Memory System Redesign

## Current Problem

The existing summarization system was built around token count limits and model compensations, not human cognition.  
- Summarization is triggered by:
  - Hitting a token threshold (>1024 tokens).
  - Inactivity detection (15+ minutes idle) triggered every 60 seconds by the Scheduler.

This compensates for model weaknesses but does not mirror human conversational memory patterns.

---

## New Summarization Triggers (Human-Centric)

Summaries should be triggered based on **natural cognitive segmentation**, not arbitrary thresholds.

### Triggers:
- **Platform Change:**  
  - Already trackable via platform metadata.
  - Summarize buffer on platform swap (e.g., iMessage → Discord).

- **Topic Change:**  
  - Use a lightweight BackgroundTask after message POST.
  - BackgroundTask asks LLM to detect active conversational keywords.
  - If significant keyword/topic shift is detected, summarize prior buffer.

- **Time of Day Change:**
  - Hard-coded static times ("morning", "afternoon", "evening") trigger summarization.
  - Minor risk of mid-conversation cuts, but acceptable.
  - Daily aggregation allows smoothing of small fragmentations.

- **Inactivity (Idle Reset):**
  - Inactivity timer still exists but is reframed:  
    - Not as "save tokens," but as "session memory anchor."

---

## Summary Depth & Layering

- **Daily Summaries:**
  - 128 token cap per day.
  - Keep **all** daily summaries — no deletion.

- **Weekly Summaries:**
  - Monday to Sunday window.
  - Compress daily summaries into a weekly meta-summary.

- **Monthly Summaries:**
  - Calendar month boundaries.
  - Further compress weekly summaries.

- **Yearly Summaries:**
  - **Optional.** Not critical unless needed later.

This layering allows:
- Semantically searching by natural human intervals.
- Asking things like "what did we talk about last Thursday?" without reconstructing from raw logs.

---

## Buffer vs. Memory Storage Design

| Layer | Storage | Reason |
|:--|:--|:--|
| **Live Buffer** | SQLite (local to Ledger service) | Fast, isolated, disposable. No cross-service DB sharing. |
| **Summaries & Memories** | ChromaDB (shared) | Centralized, semantic search optimized, scaling cleanly with memory growth. |

Notes:
- No SQLite sharing across services.
- ChromaDB is the only shared DB — for finalized summaries and long-term memory.

---

## Summary Document Schema in Chroma

```json
{
  "document": "Final compressed summary text.",
  "timestamp_begin": "2024-06-10T08:00:00Z",
  "timestamp_end": "2024-06-10T12:00:00Z",
  "summary_type": "morning",
  "keywords": ["AWS migration", "Terraform", "incident response", "Northbeam project"]
}
```

### Fields:
- `document`: Finalized, compressed summary.
- `timestamp_begin`: Start of summary window (ISO8601).
- `timestamp_end`: End of summary window (ISO8601).
- `summary_type`: Categorical time anchor (morning, afternoon, evening, daily, weekly, monthly, periodic).
- `keywords`: List of real topics, activities, or events.  
  - **No** adjectives.
  - **No** emotional states.
  - Focus on concrete nouns and actions.

---

## Key System Behaviors

- **Topic Drift Tolerance:**  
  - Allow for flexible drift without premature fragmentation.
  - Summaries re-roll up daily, minimizing loss of continuity.

- **Background Summarization:**  
  - No inference-time summarization.
  - BackgroundTasks and scheduled rollups only.

- **Semantic Recall Optimization:**  
  - Finalized summaries indexed into Chroma.
  - User retrieval based on keywords, timestamps, or natural intervals ("last week," "yesterday").

- **Failure Mode Handling:**  
  - If a conversation heavily drifts or loops, the system can still aggregate fragments into a single daily/weekly narrative.

---

# Conclusion

This new system design:
- Moves from **token budget babysitting** → **cognitive realism**.
- Mirrors **how humans actually think** about conversations and memories.
- Builds a **durable, scalable memory layer** without tying live buffer flow to expensive semantic operations.
- Keeps infra simple: SQLite for hot sessions, Chroma for semantic long-term memory.
