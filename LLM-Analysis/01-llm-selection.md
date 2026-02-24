# LLM Selection — Our Use Case

## Our Scenario in One Line

We have an existing UI component library. We need LLMs to:
1. **Phase 1** — Select + populate the right components per user, role, and context (runtime)
2. **Phase 2** — Generate new component code that matches our design system (dev time)

---

## What the LLM Must Understand

For Phase 1 to work, the LLM needs to know:

| Knowledge | Where It Comes From |
|---|---|
| Which components exist | Component catalog (YAML we write) |
| Which role sees which component | `sellbot-2_0.yaml` — Section 5 (Dashboards) |
| What triggers what alert | `sellbot-2_0.yaml` — Section 1 (CSS/SLA rules) |
| What each lead stage means | `sellbot-2_0.yaml` — Section 3 (Profit Path) |
| What a "hot lead" requires | `sellbot-2_0.yaml` — Section 4 (SOPs) |
| KB answers grounded in approved docs | `sellbot-2_0.yaml` — Section 2 (PS-8) |
| AI insight triggers | `sellbot-2_0-local-llm-architecture.yaml` — 20 modules |

All of this comes from our existing YAML specs via RAG — no manual re-encoding needed.

---

## Phase 1 — LLM Selection: Runtime GenUI

### Primary: Qwen2.5-7B-Instruct

**Why this model:**
- Best tool calling accuracy at 7B parameter class
- 128K context window — fits full component catalog + business rules in one pass
- Multilingual: English + Tamil + Hinglish (matches our market)
- Apache 2.0 license — no commercial restrictions
- Outperforms Llama-3.1-8B on structured output and tool-use benchmarks
- Average latency: 300–800ms on RTX 4070+ (within our conversational target)

**What it handles:**
- WhatsApp conversation bot (MOD-A1)
- Knowledge Base Q&A with RAG (MOD-A2)
- Lead intent stage detection (MOD-B1)
- Next action task suggestion (MOD-C1)
- Component selection for CRM dashboards

**How to deploy:**
```bash
ollama pull qwen2.5:7b
# or for production:
python -m vllm.entrypoints.openai.api_server \
  --model Qwen/Qwen2.5-7B-Instruct \
  --tensor-parallel-size 2
```

---

### Pre-Filter: Qwen2.5-3B-Instruct

**Why this model:**
- Ultra-fast: <300ms even on CPU
- Handles binary/classification decisions before hitting 7B
- Saves 7B model for complex reasoning only
- Same multilingual capability as 7B sibling

**What it handles:**
- "Is this a lead query or a dashboard query?" — pre-routing
- Intent routing (MOD-A3): WhatsApp message classification
- Support ticket category (MOD-C3): loan / docs / payment
- Post-visit sentiment (MOD-A4): interested / not interested / unclear

**Decision rule:**
```
If confidence > 0.9 from 3B → use 3B result directly
If confidence < 0.9 from 3B → escalate to 7B
```

---

### Dashboard Narration: Mistral-7B-Instruct-v0.3

**Why this model:**
- Fastest 7B for pure text generation
- Clean, concise output — no unnecessary verbosity
- Ideal for dashboard summaries that must be scannable
- Apache 2.0

**What it handles:**
- Pipeline health narration (MOD-D2)
- SLA breach alert text (MOD-C2)
- Database health compliance summary (MOD-D5)
- Social media performance insights (MOD-E3)

---

### Insight Generation: Qwen2.5-32B-Instruct

**Why this model:**
- Near-frontier reasoning quality
- 128K context — can scan full daily CRM state in one pass
- Best open-source model for structured insight generation
- Runs as scheduled batch — latency not critical

**What it handles:**
- Daily Top 5 Insights (MOD-D1) — runs every morning
- Mother Document generation (MOD-E1) — on-demand
- People performance narrative (MOD-D3)
- Conversion leakage analysis (MOD-D4)

**Deploy as:**
```bash
# Dedicated GPU, scheduled batch job
ollama pull qwen2.5:32b
# Trigger: cron job at 6am daily
```

---

## Phase 1 — Decision Summary

```
User/WhatsApp message arrives
        ↓
Qwen2.5-3B classifies intent (<300ms)
        ↓
    Simple?                   Complex?
       ↓                          ↓
  3B handles directly        escalate to 7B
  (routing, classification)  (conversation, RAG, tool call)
                                   ↓
                         Qwen2.5-7B decides component
                                   ↓
                         Component rendered with data
                                   ↓
                    (if dashboard narration needed)
                                   ↓
                         Mistral-7B generates summary text
```

---

## Phase 2 — LLM Selection: UI Code Generation

### Primary: Qwen2.5-Coder-7B

**Why this model:**
- Trained specifically on code — not just a general LLM asked to code
- Follows existing component patterns from context
- Generates TypeScript/JSX that matches our codebase style
- Understands React component props, interfaces, Tailwind classes
- Apache 2.0

**What it generates:**
- New UI components based on developer description
- Component variants matching existing design system
- Props interfaces that match our YAML-defined data models

**Usage pattern:**
```
Developer: "Generate a lead comparison card showing two
            leads side by side with intent stage,
            next action, and SLA status"

LLM context: our component catalog + design tokens +
             existing similar components as examples

Output: <LeadComparisonCard /> JSX with TypeScript props
```

---

### High-Quality: DeepSeek-Coder-V2

**Why this model:**
- Stronger code quality for complex, multi-file component generation
- Understands design system patterns better than general-purpose models
- Use when Qwen2.5-Coder output needs improvement

**When to use:**
- Generating full feature-level components (not just single cards)
- When component involves complex state management
- When output must match a specific existing pattern exactly

---

### Future Option: Qwen2.5-Coder-32B

**When to use:**
- Generating full page layouts with multiple nested components
- Generating components that embed business rule logic from YAML
- When user needs "generate a complete dashboard screen" not just one component

---

## Phase 2 — What the LLM Needs as Context

For code generation to produce compatible output, feed the LLM:

```
1. Component catalog (existing components + their props)
2. Design tokens (colors, spacing, typography from design system)
3. 2-3 similar existing components as code examples
4. Business rules relevant to the component (from YAML)
5. TypeScript interfaces for the data the component will receive
```

Without this context, the LLM generates generic code. With it, the output
slots directly into the codebase.

---

## LLM Capability Matrix — Our Use Case

| Task | Model | Latency | Batch/RT |
|---|---|---|---|
| WhatsApp intent routing | Qwen2.5-3B | <300ms | Real-time |
| Support ticket triage | Qwen2.5-3B | <300ms | Real-time |
| WhatsApp conversation | Qwen2.5-7B | 300–800ms | Real-time |
| KB Q&A (RAG) | Qwen2.5-7B | 500ms–1s | Real-time |
| Lead intent detection | Qwen2.5-7B | 500ms–1s | Real-time |
| Component selection | Qwen2.5-7B | 300–600ms | Real-time |
| Dashboard narration | Mistral-7B | 200–400ms | Real-time |
| SLA breach prediction | Mistral-7B | 200–400ms | Scheduled |
| Daily Top 5 Insights | Qwen2.5-32B | 10–30s | Batch daily |
| Mother Document gen | Qwen2.5-32B | 30–120s | On-demand |
| UI code generation | Qwen2.5-Coder-7B | 2–10s | Dev-time |
| Complex component gen | DeepSeek-Coder-V2 | 5–20s | Dev-time |

---

## Why Not Cloud LLMs?

| Concern | Detail |
|---|---|
| Data privacy | CRM data (lead details, financials, client names) must not leave infra |
| Cost at scale | 500+ WhatsApp sessions/day × per-token pricing = high recurring cost |
| Latency | <300ms routing target is hard to guarantee via API |
| Compliance | GDPR/CCPA — user data processing must be controlled |
| Offline resilience | CRM must work even if internet is slow or down |

Local LLMs solve all five. Cloud LLMs (Gemini 2.5, GPT-4.1) are suitable
only for dev-time UI code generation where privacy is not a concern.
