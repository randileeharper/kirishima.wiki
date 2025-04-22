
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