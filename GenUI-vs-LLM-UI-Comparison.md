# Generative UI vs LLM for UI Code — Comparison & Our Scenario

---

## Are They the Same Thing?

**No. They are different — but they work together in our scenario.**

---

## Side-by-Side Comparison

| | Generative UI (Runtime) | LLM for UI Code (Dev Time) |
|---|---|---|
| **What it does** | LLM selects & populates existing components for users while they use the app | LLM writes new component code for developers to add to the codebase |
| **When it happens** | In production, real-time | During development |
| **Who benefits** | End user (sees adaptive UI) | Developer (gets generated code) |
| **Components** | Already exist in codebase | LLM creates them |
| **User involved?** | Yes — their context drives the UI | No — developer prompts the LLM |
| **Protocol** | AG-UI, A2UI, MCP | None — just code output |
| **Example tools** | Vercel AI SDK, CopilotKit | v0.dev, GitHub Copilot, Cursor |
| **LLM models** | Qwen2.5-7B, Mistral-7B | Qwen2.5-Coder, DeepSeek-Coder |

---

## Our Scenario — Two Phases

### Phase 1: Runtime GenUI for SellBot 2.0 (Immediate)

We have existing UI components. LLM understands our knowledge base (YAML specs — roles,
permissions, SLA rules, lead stages). When a user interacts, LLM assembles the right
components with the right data for that user's role and context.

```
CRM Executive logs in at 9am
  ↓
LLM reads: role=CRM_Executive, pending_tasks=7, hot_leads=3
  ↓
LLM selects: TaskQueue + HotLeadsList + SLAAlerts
  ↓
Renders those 3 components in priority order
  ↓
NOT the Manager's PipelineChart — role-gated
```

LLM did NOT write `<TaskQueue />`. It just decided to use it, with the right props.

---

### Phase 2: LLM Generates UI Code for Users (Future)

Users describe what they want. LLM generates actual component code that:
- Fits our existing design system
- Respects our business rules (from YAML knowledge base)
- Follows our component naming and prop patterns

```
User: "I need a lead comparison view for two properties side by side"
  ↓
LLM: generates <LeadComparisonCard /> JSX code
  ↓
Follows our component library patterns
  ↓
Respects role permissions and SLA rules
  ↓
User copies into their project
```

---

## What the LLM Needs to Know (Both Phases)

For the LLM to produce compatible, business-logic-aware UI it needs:

### 1. Component Catalog (as context / system prompt)

```yaml
components:
  - name: AccountCard
    description: Shows user account details with role and permissions
    props: [userId, showPermissions, editable]
    roles_allowed: [SuperAdmin, Manager]

  - name: LeadPipelineBoard
    description: Kanban-style lead pipeline by intent stage
    props: [assignedTo, timeframe, stage_filter]
    roles_allowed: [Manager, CRM_Executive]

  - name: SLAAlertBanner
    description: Shows overdue tasks and SLA breaches
    props: [urgency_level, task_count]
    roles_allowed: [all]
```

### 2. Business Logic as Knowledge Base (RAG over our YAML)

- Which components a role is allowed to see
- What triggers an SLA alert
- What intent stage maps to which next action
- What "hot lead" means vs. "warm lead"
- Approval gates, lock conditions, mandatory fields

### 3. Tool Calling — Maps User Intent to Component

```javascript
tools: {
  show_lead_detail: {
    description: "Show lead card when user asks about a specific lead",
    parameters: { leadId: string, view: "summary" | "full" | "history" },
    execute: ({ leadId, view }) => <LeadDetailCard id={leadId} view={view} />
  },
  show_dashboard: {
    description: "Show role-appropriate dashboard",
    parameters: { role: string, timeframe: string },
    execute: ({ role, timeframe }) => <Dashboard role={role} timeframe={timeframe} />
  }
}
```

---

## Which LLMs Are Suitable — Per Phase

### Phase 1 — Runtime GenUI (Selecting + Populating Existing Components)

| LLM | Role | Why |
|---|---|---|
| **Qwen2.5-3B** | Pre-filter / intent router | Ultra-fast (<300ms), classifies "is this a lead query or a dashboard query?" |
| **Qwen2.5-7B** | Primary decision maker | Best tool calling at 7B, 128K context holds full component catalog + business rules, Tamil/Hinglish support |
| **Mistral-7B** | Dashboard routing | Fastest for simple component selection, concise output |

Qwen2.5-7B can hold the entire component catalog + key business rules in its 128K context
window — no fine-tuning needed initially. Just a well-structured system prompt + RAG.

---

### Phase 2 — UI Code Generation (Writing New Components)

| LLM | Role | Why |
|---|---|---|
| **Qwen2.5-Coder-7B** | Day-to-day code gen | Trained on code, follows existing patterns, generates JSX/TypeScript |
| **DeepSeek-Coder-V2** | Complex components | Strong code quality, understands component library patterns |
| **Qwen2.5-Coder-32B** | Full feature generation | Generates complete feature-level components with business logic embedded |

---

## Implementation Path

```
Step 1: Build component library (independent of LLM)
          ↓
Step 2: Write component catalog YAML
          ↓
Step 3: Load YAML specs into RAG (Qdrant + multilingual-e5-large)
          ↓
Step 4: Set up Qwen2.5-7B via Ollama/vLLM with tool calling
          ↓
Step 5: Define tools that map to your components
          ↓
Step 6: Runtime GenUI working — LLM assembles UI per user/role
          ↓
Step 7 (Future): Add Qwen2.5-Coder for user-facing code generation
```

---

## Summary

```
Generative UI (Runtime)            LLM for UI Code (Dev Time)
───────────────────────────        ──────────────────────────
LLM selects existing               LLM writes new component
components for users               code for developers

Happens in production              Happens in development

User sees result                   Developer reviews + ships

Uses: tool calling                 Uses: code generation models
      context window                     design system context
      RAG over YAML KB                   codebase awareness

Models: Qwen2.5-3B (router)        Models: Qwen2.5-Coder-7B
        Qwen2.5-7B (primary)               DeepSeek-Coder-V2
        Mistral-7B (dashboards)            Qwen2.5-Coder-32B
```

**You are going in the right direction.**
Both phases run on the same local infrastructure: Ollama + vLLM.
Different models, same stack.
