# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **research and specification repository** for **SellBot 2.0** — a CRM system with Generative UI (GenUI) capabilities. It contains no executable code; all content is YAML specifications, architectural plans, and research documentation.

## No Build System

There is no `package.json`, `requirements.txt`, or any build tooling. There are no commands to run, no tests to execute, and no linting to perform. Work here consists entirely of reading, writing, and refining YAML and Markdown documents.

## Repository Structure

```
sellbot-2_0.yaml                          # Complete product spec (CSS-1 to CSS-5, all CRM modules)
sellbot-2_0-local-llm-architecture.yaml  # AI module definitions (MOD-A1 through MOD-F1)
GenUI-vs-LLM-UI-Comparison.md            # Phase 1 vs Phase 2 strategy overview
UX-Design-Without-Designers-Summary.md  # GenUI UX patterns and architectural decisions
Generative-UI/                           # Generic GenUI research
  architecture.yml                       # Layer model, patterns, model selection reference
  local-llm-models.yml                   # Every local LLM with VRAM, context window, use cases
LLM-Analysis/                            # SellBot-specific LLM planning
  llm-stack.yml                          # Full deployment config: models, hardware, RAG
  02-phase1-runtime-genui.md             # Tool definitions, role-based flows, Zod validation
  04-knowledge-base-rag.md               # RAG/vector DB strategy and collections
  05-tool-calling-patterns.md            # 20+ tool-to-component mappings
```

## Architecture Overview

### Two-Phase Implementation

**Phase 1 — Runtime GenUI (current focus):** LLM *selects* existing React components and populates them with data. No code is generated. Tool calling maps user intent → component + validated props.

**Phase 2 — UI Code Generation (future):** LLM *writes* new JSX components from natural language descriptions. Requires Phase 1 as a foundation.

### GenUI Core Loop

```
User Input → Intent Recognition (Qwen2.5-3B) → RAG Retrieval (business rules from YAML)
→ Decision Making (Qwen2.5-7B, tool calling) → Zod Schema Validation
→ Component Render (React) → User Feedback
```

### LLM Stack (Planned)

| Role | Model | Runtime |
|------|-------|---------|
| Intent Router | Qwen2.5-3B-Instruct | Ollama |
| Decision Maker | Qwen2.5-7B-Instruct | Ollama (dev) / vLLM (prod) |
| Dashboard Narrator | Mistral-7B-Instruct-v0.3 | Ollama |
| Batch Insights | Qwen2.5-32B-Instruct | vLLM (scheduled) |
| Code Generation (Phase 2) | Qwen2.5-Coder-7B / DeepSeek-Coder-V2 | vLLM |

### Business Logic Pillars (from `sellbot-2_0.yaml`)

The product is structured around five CSS pillars:
- **CSS-1:** Roles + Hierarchy + Permissions (SuperAdmin, Manager, CRM Executive, Sales Partner, L3)
- **CSS-2:** Mandatory Data + Locks + Validation (data quality enforcement)
- **CSS-3:** SLA Timers + Task System + Escalations
- **CSS-4:** Approval System + Audit Trail (human-in-loop gates)
- **CSS-5:** Notification Control (WhatsApp / Email triggers)

### Critical Design Rules

- **Zero-tolerance validation:** Every LLM tool call output must pass Zod schema validation before touching CRM state. No exceptions for MOD-A2 (Knowledge Base), MOD-B1 (L3 Forms), MOD-C1 (Task suggestion).
- **Hallucination prevention:** Knowledge Base answers must come *only* from RAG-retrieved chunks — never from LLM parametric memory.
- **Privacy-first:** All LLM inference stays on-device (local models). No data leaves to cloud APIs.
- **Multilingual:** Tamil and Hinglish are first-class requirements for prompts and outputs.

### RAG Collections (Qdrant)

| Collection | Contents | Embeddings |
|-----------|---------|-----------|
| `crm_rules` | Business rules, SLA, role permissions | multilingual-e5-large (1024d) |
| `kb_documents` | Approved WhatsApp knowledge base docs | multilingual-e5-large (1024d) |

### Frontend Stack (Planned)

- Next.js 15, React, Vercel AI SDK (`streamUI` for RSC), Zod
- Protocols: AG-UI (CopilotKit) and A2UI for agent-to-component communication
