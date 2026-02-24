# Knowledge Base & RAG — YAML Specs as LLM Memory

## The Core Idea

Our two YAML files contain everything the LLM needs to know about the business:
- Role permissions and hierarchy
- SLA rules and escalation logic
- Lead stage definitions and transitions
- Approval gates and mandatory fields
- AI module responsibilities
- WhatsApp flow logic

Instead of hardcoding all of this into the system prompt (too large, too rigid),
we store it in a vector database and retrieve only what is relevant per request.

---

## What Goes Into the Knowledge Base

### From `sellbot-2_0.yaml`

| Section | Content | Used By |
|---|---|---|
| CSS-1 | Role hierarchy, permissions per role | Phase 1 — blocks wrong components per role |
| CSS-2 | Mandatory fields, validation rules | Phase 1 — triggers form prompts |
| CSS-3 | SLA timers, escalation triggers | Phase 1 — surfaces SLA alerts |
| CSS-4 | Approval workflows | Phase 1 — shows approval queue |
| PS-8 | Knowledge Base — approved documents | MOD-A2 — KB Q&A RAG source |
| PP (I1–I3) | Lead intent stage definitions | MOD-B1 — intent detection |
| Section 4 | Role SOPs | MOD-C1 — next action suggestion |
| Section 9 | AI insight trigger conditions (A1–A10) | MOD-D1 — daily insights |
| Section 10 | WhatsApp flow logic (W1–W5) | MOD-A1 — conversation bot |

### From `sellbot-2_0-local-llm-architecture.yaml`

| Section | Content | Used By |
|---|---|---|
| Module definitions | What each of 20 AI modules does | System prompt construction |
| Model routing | Which model handles which module | Request routing layer |
| Latency targets | <300ms, <800ms, etc. | Performance monitoring |

---

## RAG Architecture

```
┌───────────────────────────────────────────────────┐
│                KNOWLEDGE BASE                     │
│                                                   │
│  sellbot-2_0.yaml  +  architecture.yaml           │
│         ↓                                         │
│  Chunked into semantic sections                   │
│  (each rule / SOP / stage definition = 1 chunk)  │
│         ↓                                         │
│  Embedded via multilingual-e5-large               │
│  (supports English + Tamil + Hinglish)            │
│         ↓                                         │
│  Stored in Qdrant vector database                 │
└───────────────────────────────────────────────────┘
            ↓ (at request time)
┌───────────────────────────────────────────────────┐
│               RETRIEVAL                           │
│                                                   │
│  User query / context vector                      │
│         ↓                                         │
│  Qdrant semantic search                           │
│         ↓                                         │
│  Top 5 most relevant YAML chunks retrieved        │
│         ↓                                         │
│  Injected into LLM prompt as context              │
└───────────────────────────────────────────────────┘
```

---

## Chunking Strategy

Do NOT dump the entire YAML as one chunk. Split by logical unit:

```python
chunks = [
  # Each chunk = one retrievable rule/definition

  {
    "id": "css1_role_crm_executive",
    "content": "CRM Executive role: Can view own assigned leads only. Cannot view team pipeline. Cannot approve KB documents. Must complete L3 form before hot/warm/cold tagging.",
    "metadata": { "section": "CSS-1", "role": "CRM_Executive", "type": "permission" }
  },

  {
    "id": "css3_sla_hot_lead",
    "content": "Hot lead SLA rule: Hot leads must be contacted within 2 hours of inquiry. If no contact in 2 hours, escalate to Manager. If no contact in 4 hours, escalate to Super Admin.",
    "metadata": { "section": "CSS-3", "type": "sla_rule", "stage": "hot" }
  },

  {
    "id": "pp_i2_definition",
    "content": "Intent Stage I2 (Interest): Lead has been qualified and shown project information. L3 form must be completed at this stage. Hot/warm/cold tagging is locked until L3 is complete.",
    "metadata": { "section": "PP", "stage": "I2", "type": "stage_definition" }
  },

  {
    "id": "pp_l3_lock_rule",
    "content": "Stage lock rule: No lead can be tagged as hot, warm, cold, or junk without completing the L3 form. CRM Executive must complete L3 before any tagging action is allowed.",
    "metadata": { "section": "PP", "type": "business_rule", "rule": "l3_lock" }
  },

  {
    "id": "css2_mandatory_fields",
    "content": "Mandatory fields for lead entry: Name, Phone, Source, Assigned Executive. No lead record can be saved without these 4 fields. This prevents garbage-in data.",
    "metadata": { "section": "CSS-2", "type": "validation_rule" }
  }
]
```

---

## Retrieval at Request Time

### Example: CRM Exec Opens Lead Detail

**Query constructed from context:**
```
"CRM Executive viewing lead Ramesh Kumar, stage I2, L3 not completed,
SLA due tomorrow, next action needed"
```

**Qdrant retrieves:**
```
1. css3_sla_hot_lead         (SLA rule — due tomorrow triggers this)
2. pp_l3_lock_rule           (L3 not completed — must prompt)
3. pp_i2_definition          (Stage I2 definition and requirements)
4. css1_role_crm_executive   (Role permission — what exec can do)
5. section4_crm_exec_sop     (SOP for next action at I2 stage)
```

**These 5 chunks injected into LLM prompt:**
```
LLM now knows exactly what to do:
→ Surface SLA timer (urgent)
→ Block hot/warm/cold tagging (L3 lock rule)
→ Prompt L3 form completion
→ Suggest "Schedule site visit" as next action (SOP)
→ Show only exec-permitted components (role rule)
```

---

## Two Separate RAG Stores

### Store 1: Business Rules (for Phase 1 — Runtime)

| Item | Detail |
|---|---|
| Source | `sellbot-2_0.yaml` sections 1–5, 9, 10 |
| Embedding model | `multilingual-e5-large` |
| Vector DB | Qdrant collection: `crm_rules` |
| Retrieval | At every LLM call — top 5 relevant rules |
| Update frequency | When YAML spec changes |

---

### Store 2: Approved KB Documents (for MOD-A2 — KB Q&A)

| Item | Detail |
|---|---|
| Source | PS-8 approved Mother Documents (FAQs, scripts, objection handling) |
| Embedding model | `multilingual-e5-large` |
| Vector DB | Qdrant collection: `kb_documents` |
| Retrieval | Only when WhatsApp user asks a product/project question |
| Update frequency | When new KB document is approved via PS-8 workflow |
| Critical rule | LLM ONLY answers from retrieved chunks — no hallucination |

---

## Setup Steps

### Step 1: Install Qdrant

```bash
docker run -p 6333:6333 qdrant/qdrant
```

### Step 2: Install Embedding Model

```bash
pip install sentence-transformers
```

### Step 3: Chunk and Index YAML

```python
from sentence_transformers import SentenceTransformer
from qdrant_client import QdrantClient
from qdrant_client.models import VectorParams, Distance

model = SentenceTransformer("intfloat/multilingual-e5-large")
client = QdrantClient(host="localhost", port=6333)

# Create collection
client.create_collection(
  collection_name="crm_rules",
  vectors_config=VectorParams(size=1024, distance=Distance.COSINE)
)

# Index chunks
for chunk in chunks:
  vector = model.encode(chunk["content"]).tolist()
  client.upsert(
    collection_name="crm_rules",
    points=[{
      "id": chunk["id"],
      "vector": vector,
      "payload": { "content": chunk["content"], **chunk["metadata"] }
    }]
  )
```

### Step 4: Retrieve at Runtime

```python
def retrieve_rules(query: str, role: str, top_k: int = 5):
  query_vector = model.encode(query).tolist()
  results = client.search(
    collection_name="crm_rules",
    query_vector=query_vector,
    limit=top_k,
    query_filter={  # only retrieve rules applicable to this role
      "must": [
        {"key": "role", "match": {"any": [role, "all"]}}
      ]
    }
  )
  return [r.payload["content"] for r in results]
```

---

## Why This Is Better Than Hardcoding Rules

| Hardcoded Rules in Prompt | RAG from YAML |
|---|---|
| Prompt becomes 50,000+ tokens | Prompt stays lean — only relevant rules |
| Update rules = redeploy code | Update rules = re-index YAML |
| All rules loaded for every request | Only relevant rules loaded per request |
| Hard to maintain as spec grows | YAML is single source of truth |
| Token cost goes up with every rule | Cost stays flat regardless of spec size |
