# Phase 1 — Runtime GenUI: LLM Selects Existing Components

## What Phase 1 Means

Our component library already exists. The LLM does NOT write code.
It decides:
- **Which component** to show this user right now
- **Which data** to populate it with
- **In what order** to present multiple components
- **What to hide** based on role and context

---

## The Full Runtime Flow

```
User opens CRM / sends WhatsApp message
            ↓
  ┌─────────────────────────────────┐
  │  CONTEXT ASSEMBLY               │
  │  - user role                    │
  │  - current view/page            │
  │  - lead/task state              │
  │  - time of day                  │
  │  - recent actions               │
  └────────────┬────────────────────┘
               ↓
  ┌─────────────────────────────────┐
  │  RAG RETRIEVAL                  │
  │  Pull relevant rules from       │
  │  YAML knowledge base:           │
  │  - role permissions             │
  │  - SLA rules                    │
  │  - stage definitions            │
  └────────────┬────────────────────┘
               ↓
  ┌─────────────────────────────────┐
  │  Qwen2.5-3B (Pre-Filter)        │
  │  Classifies: what kind of       │
  │  request is this?               │
  │  < 300ms                        │
  └────────────┬────────────────────┘
               ↓
  ┌─────────────────────────────────┐
  │  Qwen2.5-7B (Decision Maker)    │
  │  Tool calling: which component? │
  │  What props?                    │
  │  300–800ms                      │
  └────────────┬────────────────────┘
               ↓
  ┌─────────────────────────────────┐
  │  SCHEMA VALIDATION              │
  │  Zod validates LLM output       │
  │  before touching UI state       │
  └────────────┬────────────────────┘
               ↓
  ┌─────────────────────────────────┐
  │  COMPONENT RENDERED             │
  │  Existing React component       │
  │  mounted with validated props   │
  └─────────────────────────────────┘
```

---

## Role-Based Component Decisions

### Super Admin — Login at 9am

**Context fed to LLM:**
```json
{
  "role": "SuperAdmin",
  "time": "09:00",
  "pending_approvals": 3,
  "sla_breaches_today": 2,
  "daily_insights_ready": true
}
```

**LLM tool calls:**
```
show_insights_panel(top=5)
show_approval_queue(count=3, urgent=true)
show_sla_breach_alerts(count=2)
show_platform_health_summary()
```

**Result:** 4 components assembled in priority order. No navigation needed.

---

### Manager — Opens App Mid-Day

**Context fed to LLM:**
```json
{
  "role": "Manager",
  "time": "14:30",
  "team_size": 8,
  "hot_leads_uncontacted": 4,
  "pending_approvals": 1,
  "site_visits_today": 3
}
```

**LLM tool calls:**
```
show_pipeline_board(filter="hot_uncontacted", priority=true)
show_team_activity_feed(today=true)
show_approval_queue(count=1)
show_visit_schedule(date="today")
```

---

### CRM Executive — Opens a Specific Lead

**Context fed to LLM:**
```json
{
  "role": "CRM_Executive",
  "current_view": "LeadDetail",
  "lead": {
    "id": "lead_123",
    "name": "Ramesh Kumar",
    "stage": "I2",
    "last_contact": "3 days ago",
    "sla_due": "tomorrow 10am",
    "l3_completed": false,
    "visit_scheduled": false
  }
}
```

**LLM tool calls:**
```
show_lead_header(leadId="lead_123")
show_sla_timer(due="tomorrow 10am", urgency="high")
show_l3_form_prompt(reason="L3 not completed — required for hot/warm/cold tagging")
show_next_action_panel(suggestion="Schedule site visit")
show_interaction_history(leadId="lead_123", last=10)
```

**Result:** Lead page is assembled with urgency context. L3 prompt surfaces automatically because stage lock rule is in YAML knowledge base.

---

### Sales Partner — Opens App

**Context fed to LLM:**
```json
{
  "role": "SalesPartner",
  "assigned_leads": 12,
  "visits_today": 2,
  "hot_leads": 3,
  "referrals_pending": 1
}
```

**LLM tool calls:**
```
show_personal_lead_list(filter="hot", sort="sla_due_asc")
show_visit_schedule(today=true)
show_referral_status(pending=1)
```

Note: LLM will NOT call `show_team_activity_feed()` — role permission in YAML blocks it.

---

## Tool Definitions (Component Catalog)

Each tool maps to one existing React component:

```typescript
const tools = {

  show_lead_header: {
    description: "Show lead name, contact info, intent stage badge, and assigned exec",
    parameters: z.object({
      leadId: z.string(),
      showContactActions: z.boolean().default(true)
    }),
    execute: ({ leadId, showContactActions }) =>
      <LeadHeader id={leadId} showActions={showContactActions} />
  },

  show_sla_timer: {
    description: "Show SLA countdown timer with urgency color coding. Use when SLA is due within 24 hours.",
    parameters: z.object({
      due: z.string(),
      urgency: z.enum(["low", "medium", "high", "breached"])
    }),
    execute: ({ due, urgency }) =>
      <SLATimer dueAt={due} level={urgency} />
  },

  show_pipeline_board: {
    description: "Show lead pipeline board organized by intent stage (I1, I2, I3)",
    parameters: z.object({
      filter: z.enum(["all", "hot", "warm", "cold", "hot_uncontacted"]).default("all"),
      assignedTo: z.string().optional(),
      priority: z.boolean().default(false)
    }),
    execute: ({ filter, assignedTo, priority }) =>
      <PipelineBoard filter={filter} assignedTo={assignedTo} priority={priority} />
  },

  show_l3_form_prompt: {
    description: "Show prompt to complete L3 form. Use when lead is I2+ but L3 is not filled.",
    parameters: z.object({
      reason: z.string(),
      leadId: z.string()
    }),
    execute: ({ reason, leadId }) =>
      <L3FormPrompt leadId={leadId} reason={reason} />
  },

  show_insights_panel: {
    description: "Show AI-generated daily insights. Only for SuperAdmin and Manager roles.",
    parameters: z.object({
      top: z.number().min(1).max(10).default(5)
    }),
    execute: ({ top }) =>
      <InsightsPanel count={top} />
  },

  show_next_action_panel: {
    description: "Show next recommended action for a lead with one-click execute options",
    parameters: z.object({
      leadId: z.string(),
      suggestion: z.string(),
      actions: z.array(z.string()).optional()
    }),
    execute: ({ leadId, suggestion, actions }) =>
      <NextActionPanel leadId={leadId} suggestion={suggestion} quickActions={actions} />
  },

  show_approval_queue: {
    description: "Show pending approvals. Only for Manager and SuperAdmin.",
    parameters: z.object({
      count: z.number(),
      urgent: z.boolean().default(false)
    }),
    execute: ({ count, urgent }) =>
      <ApprovalQueue count={count} highlightUrgent={urgent} />
  },

  show_nurture_reactivation: {
    description: "Show reactivation panel for cold/dormant leads with AI-drafted message",
    parameters: z.object({
      leadId: z.string(),
      daysSinceContact: z.number(),
      draftMessage: z.string()
    }),
    execute: ({ leadId, daysSinceContact, draftMessage }) =>
      <NurtureReactivationPanel
        leadId={leadId}
        dormantFor={daysSinceContact}
        aiDraft={draftMessage}
      />
  }

}
```

---

## System Prompt Structure

The system prompt is what gives the LLM its "personality" and business rules:

```
You are the SellBot 2.0 CRM assistant.

ROLE: {user.role}
USER: {user.name}

YOUR RULES:
- Never show components the user's role cannot access
- Always surface SLA timers when due within 24 hours
- Always prompt for L3 form if lead is I2+ and L3 is incomplete
- Hot leads with no contact in 3+ days get nurture reactivation
- Never hallucinate lead data — only use data provided in context

AVAILABLE COMPONENTS:
{component_catalog}

CURRENT CRM STATE:
{crm_state_json}

RELEVANT BUSINESS RULES (from KB):
{rag_retrieved_rules}

Respond ONLY by calling the appropriate tools.
Do not generate text responses to the user directly.
```

---

## Validation Layer (Critical)

Every LLM tool call output must pass schema validation before rendering:

```typescript
// Example validation for show_pipeline_board
const PipelineBoardSchema = z.object({
  filter: z.enum(["all", "hot", "warm", "cold", "hot_uncontacted"]),
  assignedTo: z.string().uuid().optional(),
  priority: z.boolean()
})

function safeRender(toolName: string, rawArgs: unknown) {
  const schema = componentSchemas[toolName]
  const result = schema.safeParse(rawArgs)

  if (!result.success) {
    console.error(`LLM output failed validation for ${toolName}:`, result.error)
    return <FallbackComponent toolName={toolName} />  // safe fallback
  }

  return tools[toolName].execute(result.data)
}
```

This pattern prevents the "Telerik Grid hallucination" problem —
wrong field names or invalid enum values are caught before touching state.

---

## What Phase 1 Does NOT Do

| NOT in Phase 1 | Why |
|---|---|
| LLM writes new JSX code | That is Phase 2 |
| LLM modifies component source files | Never — components are read-only |
| LLM directly updates CRM database | Only via validated tool calls to API |
| LLM shows components outside role permission | System prompt + validation blocks this |
| LLM answers KB questions without RAG grounding | Hallucination risk — always RAG-grounded |
