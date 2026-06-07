# 🧠 First RAG System — n8n + Gemini + Supabase + Groq

A complete **Retrieval Augmented Generation (RAG)** system built using n8n, Google Gemini Embeddings, Supabase pgvector, and Groq AI. This system allows you to ask questions about your documents and get accurate AI-generated answers based on your own data.

---

## 🤔 What is RAG?

**RAG = Retrieval Augmented Generation**

| Part | Meaning | Tool Used |
|------|---------|-----------|
| **R — Retrieval** | Search relevant chunks from your data | Gemini Embedding + Supabase pgvector |
| **A — Augmented** | Add context to the AI prompt | n8n Code/Expression |
| **G — Generation** | Generate accurate answer | Groq (llama-3.3-70b-versatile) |

---

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| **n8n** | Workflow automation |
| **Google Gemini** | Text embeddings (gemini-embedding-001) |
| **Supabase** | PostgreSQL + pgvector database |
| **Groq AI** | Fast LLM response generation |
| **Postman** | API testing |

---

## 📊 Database Setup

### Enable pgvector Extension
```sql
create extension if not exists vector;
```

### Create Documents Table
```sql
create table documents (
  id bigserial primary key,
  content text,
  embedding vector(2048)
);
```

### Create Search Function
```sql
create or replace function match_documents(
  query_embedding vector(2048),
  match_count int
)
returns table(id bigint, content text, similarity float)
language sql
as $$
  select id, content, 1 - (embedding <=> query_embedding) as similarity
  from documents
  order by embedding <=> query_embedding
  limit match_count;
$$;
```

> **Note:** Gemini `gemini-embedding-001` produces **2048 dimensions**

---

## 🔄 Workflow 1 — Data Load (Knowledge Base)

**Endpoint:** `POST /load-data`

### Flow
```
Postman → Webhook → Gemini Embedding → Supabase Insert
```

### Step by Step

**Node 1 — Webhook**
- Method: `POST`
- Path: `load-data`

**Node 2 — HTTP Request (Gemini)**
- Method: `POST`
- URL: `https://generativelanguage.googleapis.com/v1beta/models/gemini-embedding-001:embedContent?key=YOUR_GEMINI_KEY`
- Body:
```json
{
  "content": {
    "parts": [
      {
        "text": "{{ $json.body.text }}"
      }
    ]
  }
}
```

**Node 3 — Supabase (Create Row)**
- Table: `documents`
- Fields:
  - `content` → `{{ $('Webhook').item.json.body.text }}`
  - `embedding` → `{{ JSON.stringify($json.embedding.values) }}`

### Postman Request
```json
POST /load-data

{
  "text": "Club Management System mein 3 plans hain. Basic plan 999 rupees 30 din ke liye. Premium plan 1999 rupees 60 din ke liye."
}
```

---

## 🔍 Workflow 2 — RAG Query

**Endpoint:** `POST /query`

### Flow
```
Postman → Webhook → Gemini Embedding → Supabase Vector Search → Groq AI → Response
```

### Step by Step

**Node 1 — Webhook**
- Method: `POST`
- Path: `query`
- Respond: `Using Respond to Webhook Node`

**Node 2 — HTTP Request (Gemini — Question Embedding)**
- Method: `POST`
- URL: `https://generativelanguage.googleapis.com/v1beta/models/gemini-embedding-001:embedContent?key=YOUR_GEMINI_KEY`
- Body:
```json
{
  "content": {
    "parts": [
      {
        "text": "{{ $json.body.question }}"
      }
    ]
  }
}
```

**Node 3 — HTTP Request (Supabase Vector Search)**
- Method: `POST`
- URL: `https://YOUR_PROJECT_ID.supabase.co/rest/v1/rpc/match_documents`
- Headers:
  - `apikey`: `YOUR_SUPABASE_ANON_KEY`
  - `Content-Type`: `application/json`
- Body:
```json
{
  "query_embedding": {{ JSON.stringify($json.embedding.values) }},
  "match_count": 3
}
```

**Node 4 — HTTP Request (Groq AI)**
- Method: `POST`
- URL: `https://api.groq.com/openai/v1/chat/completions`
- Headers:
  - `Authorization`: `Bearer YOUR_GROQ_API_KEY`
- Body:
```json
{
  "model": "llama-3.3-70b-versatile",
  "messages": [
    {
      "role": "system",
      "content": "Tu ek helpful assistant hai. Sirf niche diye context ke basis pe answer do."
    },
    {
      "role": "user",
      "content": "Context: {{ $('HTTP Request2').first().json.content }}\n\nSawal: {{ $('Rag_query').first().json.body.question }}"
    }
  ]
}
```

**Node 5 — Respond to Webhook**
- Respond With: `First Incoming Item`

### Postman Request
```json
POST /query

{
  "question": "Basic plan ki price kya hai?"
}
```

### Expected Response
```json
{
  "answer": "Basic plan ki price 999 rupees hai aur 30 din ke liye valid hai."
}
```

---

## 📦 Chunks Loaded — Club Management System

| ID | Content |
|----|---------|
| 2 | Club Management System mein 3 plans hain — Basic 999rs, Premium 1999rs, VIP 2999rs |
| 3 | Member Registration workflow — Webhook, email check, bcrypt, JWT, WhatsApp |
| 4 | Login workflow — JWT verify, member data, Groq AI summary |
| 5 | Payment workflow — Razorpay, pending to active, WhatsApp confirmation |
| 6 | Security features — JWT, bcrypt, duplicate check, enum constraints |
| 7 | Daily Reminder — Schedule trigger, expiry check, 3 days before WhatsApp |

---

## 💡 Key Concepts Learned

### Chunking
Bada document → Chhote meaningful pieces → Har piece alag row in Supabase

### Embedding
```
Text → Gemini API → [0.0057, 0.0064, 0.0357...] (2048 numbers)
Ye numbers text ka "meaning" represent karte hain
```

### Vector Search
```
Question ka bhi embedding banta hai
Supabase mein compare hota hai — similarity score milti hai
Sabse similar chunk return hota hai
```

### Generation
```
Groq ko: Context (matched chunk) + Question dete hain
Groq: Sirf us context ke basis pe answer deta hai
Result: Accurate, hallucination-free answer!
```

---

## ⚙️ APIs Used

| API | Endpoint | Purpose |
|-----|---------|---------|
| Gemini | `/v1beta/models/gemini-embedding-001:embedContent` | Text → Vector |
| Supabase | `/rest/v1/rpc/match_documents` | Vector similarity search |
| Groq | `/openai/v1/chat/completions` | Answer generation |

---

## 🔑 Environment Variables Needed

```
GEMINI_API_KEY=AIzaSy...
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_ANON_KEY=sb_publishable_...
GROQ_API_KEY=gsk_...
```

---

## 🚀 Future Improvements

- [ ] Automatic chunking with Code node (split large docs)
- [ ] Multiple document support
- [ ] Similarity score threshold filter
- [ ] WhatsApp integration for Q&A
- [ ] FastAPI version of this RAG system
- [ ] LangChain/LlamaIndex implementation

---

## 👨‍💻 Author

**Akash Raghuwanshi**  
AI Automation Engineer | n8n + Python + AI  
GitHub: [github.com/AkashRag](https://github.com/AkashRag)

*Built as part of AI Automation Engineering journey — June 2026*
