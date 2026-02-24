# SellBot 2.0 — GenUI Research & Architecture

Research, LLM planning, and product specification for **SellBot 2.0** — a CRM system with Generative UI capabilities.

---

## What This Is

This repository contains the full architectural foundation for building a CRM where an LLM dynamically assembles UI at runtime based on user role and intent, with a future path to AI-generated components.

**No code lives here.** Everything is specification, research, and planning.

---

## Repository Map

| File / Folder | Contents |
|---|---|
| [sellbot-2_0.yaml](sellbot-2_0.yaml) | Complete product spec — roles, permissions, SLA rules, all CRM modules (CSS-1 to CSS-5) |
| [sellbot-2_0-local-llm-architecture.yaml](sellbot-2_0-local-llm-architecture.yaml) | AI module definitions (MOD-A1 through MOD-F1) for each LLM component |
| [GenUI-vs-LLM-UI-Comparison.md](GenUI-vs-LLM-UI-Comparison.md) | Phase 1 vs Phase 2 strategy — when to use runtime GenUI vs code generation |
| [UX-Design-Without-Designers-Summary.md](UX-Design-Without-Designers-Summary.md) | 5 GenUI architectural patterns, role evolution, case studies |
| [Generative-UI/](Generative-UI/) | Generic GenUI research — concepts, LLMs, frameworks, use cases |
| [LLM-Analysis/](LLM-Analysis/) | SellBot-specific LLM planning — model selection, tool calling, RAG, phase planning |
| [Micro-LLM-Analysis/](Micro-LLM-Analysis/) | Sub-3B model analysis — on-device inference, Sales Partner mobile app, offline mode |

---

## Two Phases

```
Phase 1 — Runtime GenUI (Now)         Phase 2 — Code Generation (Future)
──────────────────────────────         ──────────────────────────────────
LLM selects + populates existing       LLM writes new JSX components
React components per user role         matching our design system

User: "Show my leads"                  Dev: "Generate a lead comparison card"
LLM: renders <LeadBoard />             LLM: writes the component code
     with their data
```

---

## Core GenUI Loop

```
User Input
    ↓
Intent Recognition  (Qwen2.5-3B, <300ms)
    ↓
RAG Retrieval       (business rules from YAML via Qdrant)
    ↓
Decision Making     (Qwen2.5-7B, tool calling)
    ↓
Zod Validation      (all LLM output validated before touching CRM state)
    ↓
Component Render    (React + Vercel AI SDK streamUI)
```

---

## LLM Stack

```
Intent routing      → Qwen2.5-3B-Instruct      (Ollama)
Conversation + RAG  → Qwen2.5-7B-Instruct      (Ollama dev / vLLM prod)
Dashboard narrator  → Mistral-7B-Instruct-v0.3 (Ollama)
Batch insights      → Qwen2.5-32B-Instruct     (vLLM, scheduled)
Code generation     → Qwen2.5-Coder-7B / DeepSeek-Coder-V2 (Phase 2)
```

**Minimum hardware:** 1× RTX 4090 (24GB VRAM) for dev
**Production:** 2× RTX 4090 (48GB VRAM), ~20–30 concurrent sessions

---

## Product Pillars (from sellbot-2_0.yaml)

| Pillar | Focus |
|---|---|
| CSS-1 | Roles + Hierarchy + Permissions |
| CSS-2 | Mandatory Data + Locks + Validation |
| CSS-3 | SLA Timers + Task System + Escalations |
| CSS-4 | Approval System + Audit Trail |
| CSS-5 | Notification Control (WhatsApp / Email) |

---

## Key Rules

- **Local-only inference** — no data leaves to cloud APIs
- **Hallucination prevention** — KB answers come only from RAG retrieval, never from LLM memory
- **Zod validation** — every LLM tool output is validated before state mutation
- **Multilingual** — Tamil and Hinglish are first-class requirements

---

## Explore Further

- [Generative-UI/README.md](Generative-UI/README.md) — GenUI research index with quick reference
- [LLM-Analysis/README.md](LLM-Analysis/README.md) — SellBot-specific LLM decisions and phase planning
- [Micro-LLM-Analysis/README.md](Micro-LLM-Analysis/README.md) — Sub-3B models, on-device deployment, Sales Partner mobile
