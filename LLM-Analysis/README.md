# LLM-Analysis — For Our Use Case

LLM selection, architecture, and implementation planning
specific to our UI component + SellBot 2.0 CRM scenario.

---

## Files

| File | What It Covers |
|---|---|
| [01-llm-selection.md](01-llm-selection.md) | Which LLMs suit Phase 1 and Phase 2 and why |
| [02-phase1-runtime-genui.md](02-phase1-runtime-genui.md) | Runtime GenUI — LLM selects existing components per user/role |
| [03-phase2-code-generation.md](03-phase2-code-generation.md) | LLM writes new UI component code matching our design system |
| [04-knowledge-base-rag.md](04-knowledge-base-rag.md) | How YAML specs become the LLM's knowledge base via RAG |
| [05-tool-calling-patterns.md](05-tool-calling-patterns.md) | Tool calling mapped to our CRM components |
| [llm-stack.yml](llm-stack.yml) | Full LLM stack config for our scenario |

---

## Our Two Phases

```
Phase 1 (Now)                       Phase 2 (Future)
─────────────────────────           ──────────────────────────
LLM selects + populates             LLM writes new component
existing components for             code that matches our
users at runtime                    design system

User: "Show my leads"               Dev: "Generate a lead
LLM: renders <LeadBoard />                comparison card"
     with their data                LLM: writes the JSX code
```

---

## Quick Model Decisions

```
Intent routing        → Qwen2.5-3B   (fast, <300ms)
Conversation + RAG    → Qwen2.5-7B   (primary workhorse)
Dashboard narration   → Mistral-7B   (concise, fast)
Insight generation    → Qwen2.5-32B  (batch, scheduled)
UI code generation    → Qwen2.5-Coder-7B or DeepSeek-Coder-V2
```
