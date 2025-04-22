
## 1. High‑Level Architecture

- **SQLite (Buffer)**  
  - Table `messages` (as we defined) for raw chat turns.  

- **ChromaDB (Summaries)**  
  - Stores embeddings and summary texts, keyed by `conversation_id` + `summary_id`.  

- **Ledger Service**  
  - Exposes both Buffer and Summary endpoints over one FastAPI app  
  - Internally fans out: SQLite for buffer ops, ChromaDB for summary ops  

---

## 2. Endpoint List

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

---

## 3. Suggested Data Models

### SQLite: `messages` (as before)

```sql
CREATE TABLE messages (
  id                INTEGER   PRIMARY KEY AUTOINCREMENT,
  conversation_id   TEXT      NOT NULL,
  user_id           TEXT      NOT NULL,
  platform          TEXT      NOT NULL,
  platform_msg_id   TEXT      NULL,
  role              TEXT      NOT NULL CHECK(role IN ('user','assistant','system')),
  content           TEXT      NOT NULL,
  created_at        DATETIME  NOT NULL DEFAULT (STRFTIME('%Y-%m-%d %H:%M:%f','now')),
  updated_at        DATETIME  NOT NULL DEFAULT (STRFTIME('%Y-%m-%d %H:%M:%f','now')),
  deleted           BOOLEAN   NOT NULL DEFAULT 0
);
CREATE INDEX idx_messages_convo_order ON messages(conversation_id, id);
```

### ChromaDB Schema for Summaries

For each summary run, you’ll store:

- **`conversation_id`**: which chat this summary covers  
- **`summary_id`**: unique UUID or auto‑increment for this summary  
- **`summary_type`**: `"long_form"` or `"rolling_short_form"`  
- **`timestamp`**: when this summary was generated  
- **`text`**: the actual summary prose (in Chroma’s `documents`)  
- **`embedding`**: the summary embedding vector (in Chroma’s vectors)  

You can keep a small **SQLite metadata table** alongside:

```sql
CREATE TABLE summary_metadata (
  summary_id       TEXT      PRIMARY KEY,           -- UUID
  conversation_id  TEXT      NOT NULL,
  summary_type     TEXT      NOT NULL,              -- 'long_form' or 'rolling_short_form'
  created_at       DATETIME  NOT NULL DEFAULT (STRFTIME('%Y-%m-%d %H:%M:%f','now')),
  chroma_doc_id    TEXT      NOT NULL               -- the ChromaDB document ID
);
CREATE INDEX idx_summaries_convo ON summary_metadata(conversation_id);
```

---

## 4. Step‑by‑Step Implementation Guide

1. **Add Summary Metadata Table**  
   - Define `summary_metadata` in your SQLite schema.  
   - Wire up migrations or initial SQL.

2. **Install & Initialize ChromaDB Client**  
   - Create (or reuse) a ChromaDB collection called `ledger_summaries`.  

3. **Implement Summary Endpoints**  
   - **`POST /ledger/{conversation_id}/summaries`**  
     - Read buffer from SQLite (`SELECT … ORDER BY id`).  
     - Depending on `summary_type`, chunk or roll buffer text.  
     - Call your summarization model to get `summary_text`.  
     - Insert into ChromaDB: `add_documents([summary_text])` → returns `chroma_doc_id`.  
     - Store metadata row in SQLite with new `summary_id`, `chroma_doc_id`.  
     - Return `{ summary_id, summary_text, created_at }`.

   - **`GET /ledger/{conversation_id}/summaries`**  
     - Query `summary_metadata` → return list of `{ summary_id, summary_type, created_at }`.

   - **`GET /ledger/{conversation_id}/summaries/{summary_id}`**  
     - Lookup `chroma_doc_id` → fetch from ChromaDB with `get(ids=[chroma_doc_id])`.  
     - Return `{ summary_text, embedding (optional), created_at, summary_type }`.

   - **`DELETE /ledger/{conversation_id}/summaries/{summary_id}`**  
     - Remove metadata row and ChromaDB document if desired.

4. **Hook Summaries Into Your Pipeline**  
   - From Brain (or Scheduler), call POST `/summaries` whenever you hit your token threshold or at desired intervals.  
   - Use GET `/summaries/latest` in your Proxy prompt construction to pull the freshest summary.

5. **Write Tests for Summaries**  
   - 📌 Creating a summary metadata row + ChromaDB doc  
   - 📌 Fetching list of summaries in order  
   - 📌 Fetching a single summary’s text & embeddings  
   - 📌 Deleting a summary and ensuring it no longer appears  

6. **Update the Wiki**  
   - Replace your old “Ledger” docs with this combined overview.  
   - Call out the two endpoint groups (Buffer vs Summaries).  
   - Link to your SQLite migration and ChromaDB setup guides.
