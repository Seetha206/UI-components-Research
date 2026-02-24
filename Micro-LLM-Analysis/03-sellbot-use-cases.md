# Micro LLMs in SellBot 2.0

Where sub-3B models fit into the existing LLM stack, and what new capabilities they unlock.

---

## The Problem They Solve

The current SellBot 2.0 stack runs entirely on a server (Ollama or vLLM):

```
WhatsApp message
    ↓
Network round-trip to server
    ↓
Qwen2.5-3B → Qwen2.5-7B → response
    ↓
Network round-trip back
Total: 500ms–2s minimum
```

**Issues this creates:**

| Issue | Impact |
|---|---|
| Low connectivity areas | Sales Partners in site visits, remote locations — no server access |
| WhatsApp pre-screen latency | Every message hits server even for simple routing decisions |
| Data sensitivity | Lead names, contact details, financials sent to backend server |
| Battery and data cost | Constant network calls drain battery and mobile data |

Micro LLMs address all four at the device level.

---

## Architecture: Edge + Server

```
                    ┌──────────────────────────────────┐
                    │  DEVICE (Sales Partner Phone)     │
                    │                                   │
  WhatsApp message ─► Qwen3-1.7B (micro router)        │
                    │   ↓                               │
                    │  Simple request?                  │
                    │   │ Yes → respond locally         │
                    │   │ No  → forward to server       │
                    └───┼───────────────────────────────┘
                        │ (complex requests only)
                        ↓
                    ┌──────────────────────────────────┐
                    │  SERVER                           │
                    │  Qwen2.5-7B (decisions)           │
                    │  Mistral-7B (narration)           │
                    │  Qwen2.5-32B (insights)           │
                    └──────────────────────────────────┘
```

Result: Simple routing and FAQ responses stay on-device. Complex decisions escalate to server. In offline mode, the device handles what it can.

---

## Use Case 1 — WhatsApp Intent Pre-Screen

**Current flow:** Every incoming WhatsApp message → server (Qwen2.5-3B intent router, ~300ms) → response

**With micro LLM:** Qwen3-1.7B or Qwen2.5-1.5B on-device handles intent classification before any server call.

```
Incoming WhatsApp:
    ↓
On-device Qwen3-1.7B classifies:
    - "What's my lead status?" → simple → respond from local CRM cache
    - "Reschedule visit for Ramesh" → complex → forward to server
    - "What are the KB scripts for objections?" → simple → local KB chunk lookup
    - "Analyse my conversion rate this month" → complex → server (Qwen2.5-7B + RAG)
```

**Model:** Qwen3-1.7B Q4_K_M (1.1 GB RAM, tool calling supported)
**Target latency:** <100ms classification, <200ms for simple responses
**Fallback:** If confidence < 0.85, forward to server regardless

---

## Use Case 2 — Sales Partner Offline Mode

Sales Partners do site visits at construction sites, residential areas — often with no reliable internet.

**Offline capabilities with micro LLM:**

| Function | Model | What It Does |
|---|---|---|
| Lead lookup | Llama-3.2-1B or Qwen3-1.7B | Search and display cached lead data |
| Visit note capture | Qwen3-1.7B | Parse voice/text into structured visit notes |
| FAQ answering | Qwen2.5-1.5B | Answer common buyer questions from cached KB |
| L3 form pre-fill | Gemma-3-1B | Suggest form answers based on conversation |
| Intent detection | Qwen3-0.6B | Classify buyer interest from conversation |

**Sync pattern:**
```
Offline → micro LLM actions logged locally
    ↓
Connectivity restored
    ↓
Synced to server → server LLMs validate + process + update CRM
```

---

## Use Case 3 — Sales Partner Mobile App

The Sales Partner app should run on mid-range Android phones (Snapdragon 7xx series, 6–8 GB RAM).

**Recommended model:** Gemma-3n-E2B
- 2 GB effective memory footprint (fits in 6 GB RAM phone)
- Multimodal — can process photos of site visits, documents
- Handles Tamil and Hinglish via multilingual fine-tuning
- On-device: no data leaves the phone

**App capabilities with Gemma-3n-E2B:**
```
Photo of property document → parse details → auto-fill lead form
Voice note in Tamil → transcription + intent detection + next action
Buyer objection text → KB lookup + suggested response
Site visit completion → structured L3 form from conversation notes
```

---

## Use Case 4 — WhatsApp KB Q&A (Cached RAG)

Current KB Q&A: server Qwen2.5-7B + Qdrant vector search

With micro LLM:
```
Cache top-100 KB document chunks on device
    ↓
On-device Qwen2.5-1.5B + local vector index (sqlite-vec or FAISS lite)
    ↓
Query matched locally → response in <500ms without server
    ↓
Miss or low confidence → escalate to server full Qdrant RAG
```

**Model:** Qwen2.5-1.5B-Instruct (128K context — fits full KB chunk + question)
**Local vector index:** sqlite-vec (lightweight, 0 dependencies) or FAISS Mobile
**Cache update:** Sync KB chunk embeddings nightly over WiFi

---

## Use Case 5 — L3 Form Intelligence

When Sales Partner completes a site visit and fills the L3 form (mandatory for hot/warm/cold classification):

**With micro LLM:**
```
Sales Partner speaks/types visit notes
    ↓
On-device Phi-4-mini or Qwen3-1.7B
    ↓
Structured form suggestion:
  - buyer_interest: "HIGH — asked about payment plan twice"
  - intent_stage: "I2"
  - recommended_rating: "hot"
  - next_action: "Send payment plan document within 24h"
  - follow_up_date: "2026-02-26"
```

**Why on-device:** Form pre-fill is latency-sensitive (Sales Partner is standing with buyer). Server round-trip adds friction. Local inference is instant.

**Model choice:** Phi-4-mini for best form structure accuracy (GSM8K 88.6% → strong at structured output tasks); Qwen3-1.7B as lightweight alternative.

---

## Role-Based Micro LLM Allocation

| Role | Device | Micro LLM | Primary Use |
|---|---|---|---|
| Sales Partner | Android mid-range | Gemma-3n-E2B or Qwen3-1.7B | Offline CRM, visit notes, KB Q&A |
| CRM Executive | Desktop/laptop | Qwen2.5-1.5B (Ollama local) | Fast routing pre-filter |
| Manager | Desktop/laptop | None (server) | Full stack, no constraint |
| SuperAdmin | Desktop/laptop | None (server) | Full stack, no constraint |

---

## Decision Tree: On-Device vs Server

```
Incoming request
    ↓
Micro LLM classifies intent
    ↓
┌──────────────────────────────────────────────────────────┐
│ HANDLE ON-DEVICE if ALL true:                            │
│  ✓ Single lead lookup                                    │
│  ✓ Answer from cached KB (< 7 days old)                  │
│  ✓ Confidence > 0.85                                     │
│  ✓ No write to CRM required (read-only)                  │
│  ✓ No approval workflow needed                           │
└──────────────────────────────────────────────────────────┘
         │ else
         ↓
┌──────────────────────────────────────────────────────────┐
│ ESCALATE TO SERVER:                                      │
│  ✗ Pipeline-level or team analytics                      │
│  ✗ Any CRM write (task creation, stage update)           │
│  ✗ Approval required (Manager+ action)                   │
│  ✗ Daily insights (Qwen2.5-32B batch)                    │
│  ✗ Multi-lead comparison                                 │
└──────────────────────────────────────────────────────────┘
```

---

## Hardware Targets

| Target | RAM | Recommended Model | Quantization |
|---|---|---|---|
| Budget Android (6 GB RAM) | ~3 GB available | Qwen3-1.7B or Gemma-3-1B | Q4_K_M |
| Mid-range Android (8 GB RAM) | ~4 GB available | Gemma-3n-E2B or Llama-3.2-3B | INT4 |
| Flagship Android (12 GB RAM) | ~6 GB available | Phi-4-mini | Q4_K_M |
| iPhone 16+ | Metal GPU | Gemma-3n-E2B or SmolLM2-1.7B | INT4 (ExecuTorch) |
| CPU-only server (fallback) | 8–16 GB RAM | Qwen3-0.6B | Q4_K_M (Ollama) |

---

## Integration Points with Existing SellBot 2.0 Stack

| SellBot Module | Server LLM | Micro LLM Role |
|---|---|---|
| MOD-A1 (WhatsApp bot) | Qwen2.5-7B | On-device pre-screen → escalate if needed |
| MOD-A2 (KB Q&A) | Qwen2.5-7B + Qdrant | Local cached KB chunk lookup |
| MOD-A3 (Intent routing) | Qwen2.5-3B | Replaced by on-device Qwen3-1.7B for SP role |
| MOD-B1 (L3 form) | Qwen2.5-7B | On-device form pre-fill suggestion |
| MOD-C1 (Task suggestion) | Qwen2.5-7B | On-device simple next-action for cached leads |
| MOD-A4 (Post-visit sentiment) | Qwen2.5-3B | On-device Qwen3-0.6B (simpler classification) |
