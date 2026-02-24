# Tool Calling Patterns — Mapped to Our CRM Components

## What Tool Calling Does Here

Tool calling is the bridge between what the LLM decides and what the user sees.
The LLM calls a named tool → tool maps to a React component → component renders.

```
LLM says:  show_lead_header({ leadId: "123", showContactActions: true })
System:    validates args with Zod
           calls tools["show_lead_header"].execute({ leadId: "123", showContactActions: true })
UI:        renders <LeadHeader id="123" showActions={true} />
```

The LLM never writes JSX. It only calls named functions.

---

## Complete Tool Catalog — CRM Components

### Dashboard & Navigation Tools

```typescript
show_role_dashboard: {
  description: "Render the default dashboard for the logged-in user's role. Call this on login or when user navigates home.",
  parameters: z.object({
    role: z.enum(["SuperAdmin", "Manager", "CRM_Executive", "SalesPartner", "SupportAdmin"]),
    date: z.string().optional()  // defaults to today
  })
}

show_pipeline_board: {
  description: "Show lead pipeline organized by intent stage I1, I2, I3. Use when user wants to see team pipeline or filter leads by stage.",
  parameters: z.object({
    filter: z.enum(["all", "hot", "warm", "cold", "hot_uncontacted", "overdue_sla"]).default("all"),
    assignedTo: z.string().uuid().optional(),
    groupBy: z.enum(["stage", "exec", "source"]).default("stage"),
    priority: z.boolean().default(false)
  })
}

show_team_activity_feed: {
  description: "Show real-time team activity log. Only for Manager and SuperAdmin roles.",
  parameters: z.object({
    teamId: z.string().optional(),
    timeframe: z.enum(["today", "week"]).default("today"),
    filterType: z.enum(["all", "calls", "visits", "tasks"]).optional()
  })
}
```

---

### Lead Detail Tools

```typescript
show_lead_header: {
  description: "Show lead name, phone, source, assigned exec, and intent stage badge. Always show as first component on lead detail page.",
  parameters: z.object({
    leadId: z.string().uuid(),
    showContactActions: z.boolean().default(true)
  })
}

show_lead_interaction_history: {
  description: "Show log of all past interactions with this lead — calls, visits, WhatsApp messages, notes.",
  parameters: z.object({
    leadId: z.string().uuid(),
    last: z.number().min(1).max(50).default(10),
    types: z.array(z.enum(["call", "visit", "whatsapp", "note", "email"])).optional()
  })
}

show_l3_form: {
  description: "Show or prompt the L3 qualification form. Use when lead is I2+ and L3 is not completed.",
  parameters: z.object({
    leadId: z.string().uuid(),
    mode: z.enum(["prompt", "fill", "review"]).default("prompt"),
    reason: z.string().optional()
  })
}

show_lead_score: {
  description: "Show AI-generated lead score with risk flags and reasoning. Powered by MOD-B3.",
  parameters: z.object({
    leadId: z.string().uuid(),
    showReasoning: z.boolean().default(true)
  })
}
```

---

### Task & SLA Tools

```typescript
show_sla_timer: {
  description: "Show SLA countdown with urgency level. Use when SLA is due within 48 hours.",
  parameters: z.object({
    dueAt: z.string().datetime(),
    urgency: z.enum(["low", "medium", "high", "breached"]),
    taskType: z.enum(["contact", "visit_followup", "document", "approval"]).optional()
  })
}

show_next_action_panel: {
  description: "Show AI-suggested next action with quick-execute buttons. Always show when viewing a lead detail. Powered by MOD-C1.",
  parameters: z.object({
    leadId: z.string().uuid(),
    suggestion: z.string(),
    suggestedActions: z.array(z.enum([
      "call_now", "schedule_visit", "send_whatsapp",
      "complete_l3", "request_approval", "move_to_nurture"
    ])).optional()
  })
}

show_task_queue: {
  description: "Show pending task list for the current user, sorted by SLA urgency.",
  parameters: z.object({
    userId: z.string().uuid(),
    filter: z.enum(["all", "overdue", "due_today", "due_this_week"]).default("due_today"),
    limit: z.number().min(1).max(20).default(10)
  })
}

show_sla_breach_alerts: {
  description: "Show banner of SLA breaches and near-breaches. For Manager and SuperAdmin only. Powered by MOD-C2.",
  parameters: z.object({
    count: z.number(),
    urgency: z.enum(["warning", "critical", "all"]).default("all"),
    assignedTo: z.string().uuid().optional()
  })
}
```

---

### AI Insights & Reports Tools

```typescript
show_insights_panel: {
  description: "Show AI-generated Daily Top 5 Insights. For SuperAdmin and Manager only. Powered by MOD-D1.",
  parameters: z.object({
    date: z.string().optional(),   // defaults to today
    count: z.number().min(1).max(10).default(5)
  })
}

show_pipeline_health_summary: {
  description: "Show AI narration of overall pipeline health — leads by stage, conversion trends. Powered by MOD-D2.",
  parameters: z.object({
    timeframe: z.enum(["today", "week", "month"]).default("week"),
    teamId: z.string().optional()
  })
}

show_people_performance: {
  description: "Show AI-generated performance narrative for an exec or team. Powered by MOD-D3.",
  parameters: z.object({
    targetId: z.string().uuid(),
    targetType: z.enum(["individual", "team"]),
    timeframe: z.enum(["week", "month", "quarter"]).default("month"),
    showQuantitative: z.boolean().default(true),
    showQualitative: z.boolean().default(true)
  })
}

show_leakage_report: {
  description: "Show conversion leakage analysis — where leads are dropping out of pipeline and why. Powered by MOD-D4.",
  parameters: z.object({
    timeframe: z.enum(["week", "month", "quarter"]).default("month"),
    stage: z.enum(["all", "I1_to_I2", "I2_to_I3", "I3_to_booking"]).default("all")
  })
}
```

---

### WhatsApp & Conversation Tools

```typescript
send_whatsapp_message: {
  description: "Queue a WhatsApp message to a lead. Does NOT send directly — queues for exec review and approval.",
  parameters: z.object({
    leadId: z.string().uuid(),
    templateId: z.string(),
    variables: z.record(z.string()).optional(),
    requiresApproval: z.boolean().default(true)
  })
}

show_nurture_reactivation_panel: {
  description: "Show reactivation options for a cold or dormant lead with AI-drafted message. Powered by MOD-F1.",
  parameters: z.object({
    leadId: z.string().uuid(),
    daysSinceContact: z.number(),
    aiDraftMessage: z.string()
  })
}

show_kb_answer: {
  description: "Show answer to a knowledge base question, retrieved from approved documents only. Powered by MOD-A2. Never answer outside retrieved context.",
  parameters: z.object({
    question: z.string(),
    retrievedContext: z.array(z.string()),
    confidence: z.number().min(0).max(1),
    sourceDocIds: z.array(z.string())
  })
}
```

---

### Approval & Admin Tools

```typescript
show_approval_queue: {
  description: "Show list of items pending approval — KB docs, social content, campaigns. For Manager and SuperAdmin only.",
  parameters: z.object({
    types: z.array(z.enum(["kb_document", "social_post", "campaign", "lead_stage_change"])).optional(),
    count: z.number(),
    urgent: z.boolean().default(false)
  })
}

show_approval_action: {
  description: "Show approval/rejection action panel for a specific item.",
  parameters: z.object({
    itemId: z.string().uuid(),
    itemType: z.enum(["kb_document", "social_post", "campaign"]),
    currentStatus: z.enum(["pending", "under_review"])
  })
}
```

---

## Tool Call Decision Tree

```
User opens CRM
     ↓
Role = ?
     ├── SuperAdmin → show_role_dashboard + show_insights_panel + show_approval_queue
     ├── Manager    → show_role_dashboard + show_pipeline_board + show_sla_breach_alerts
     ├── CRM_Exec   → show_task_queue + show_pipeline_board(assignedTo=self)
     ├── SalesPartner → show_task_queue + show_pipeline_board(assignedTo=self, hot only)
     └── SupportAdmin → show_task_queue(type=support_tickets)

User clicks a lead
     ↓
Always: show_lead_header + show_next_action_panel + show_sla_timer (if due <48h)
     ↓
If L3 not complete AND stage >= I2 → show_l3_form(mode="prompt")
If score available → show_lead_score
If dormant > 7 days → show_nurture_reactivation_panel

User asks a WhatsApp question
     ↓
MOD-A3 classifies intent
     ├── product_question → RAG retrieve → show_kb_answer
     ├── visit_inquiry    → show_next_action_panel (schedule visit CTA)
     ├── pricing_query    → show_kb_answer (from pricing KB)
     └── support_issue    → MOD-C3 routes to support ticket
```

---

## Role Permission Guard

Wrap every tool with a role permission check:

```typescript
function guardedTool(toolName: string, userRole: string, args: unknown) {
  const allowedRoles = toolPermissions[toolName]  // from YAML CSS-1

  if (!allowedRoles.includes(userRole) && !allowedRoles.includes("all")) {
    console.warn(`Role ${userRole} attempted to call ${toolName} — blocked`)
    return null  // render nothing, no error exposed to user
  }

  return tools[toolName].execute(args)
}

// Permission map (derived from sellbot-2_0.yaml CSS-1)
const toolPermissions = {
  show_insights_panel:      ["SuperAdmin", "Manager"],
  show_approval_queue:      ["SuperAdmin", "Manager"],
  show_team_activity_feed:  ["SuperAdmin", "Manager"],
  show_people_performance:  ["SuperAdmin", "Manager"],
  show_leakage_report:      ["SuperAdmin", "Manager"],
  show_pipeline_board:      ["SuperAdmin", "Manager", "CRM_Executive"],
  show_lead_header:         ["all"],
  show_sla_timer:           ["all"],
  show_next_action_panel:   ["all"],
  show_task_queue:          ["all"],
  show_kb_answer:           ["all"],  // WhatsApp users too
}
```

This is the code implementation of the CSS-1 role hierarchy from YAML.
The YAML spec becomes enforceable code — not just documentation.
