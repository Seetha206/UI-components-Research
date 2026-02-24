# Phase 2 — LLM Generates UI Component Code

## What Phase 2 Means

A developer (or advanced user) describes a component in plain language.
The LLM generates production-ready JSX/TypeScript code that:
- Matches our existing design system
- Follows our component naming and props patterns
- Embeds our business rules (from YAML)
- Slots directly into the codebase with minimal editing

---

## Who Uses Phase 2

| User | What They Ask For | LLM Output |
|---|---|---|
| Frontend Developer | "Generate a lead comparison card for two leads" | Full React component + TypeScript interface |
| Product Manager | "I need a referral tracking widget" | Scaffolded component with placeholder logic |
| CRM Admin | "Generate a KYC update form matching our form style" | Form component with our field patterns |
| Future: End User | "Build me a custom view of my top leads" | Personalized component generated and deployed |

---

## LLM Models for Phase 2

### Primary: Qwen2.5-Coder-7B

```bash
ollama pull qwen2.5-coder:7b
```

**Best for:**
- Day-to-day component generation
- Single card/widget components
- Variants of existing components
- Fast iteration (2–5 seconds)

---

### High Quality: DeepSeek-Coder-V2

```bash
ollama pull deepseek-coder-v2
```

**Best for:**
- Complex multi-part components
- Components with state management
- When Qwen2.5-Coder output needs improvement
- Matching a very specific existing pattern

---

### Large Scale: Qwen2.5-Coder-32B (Future)

```bash
ollama pull qwen2.5-coder:32b
```

**Best for:**
- Full page/screen generation
- Components that embed complex business logic from YAML
- "Generate me a complete manager dashboard screen"

---

## What the LLM Needs as Context

### 1. Component Catalog (what already exists)

```typescript
// Feed this to LLM as context
const existingComponents = `
## Existing Components

### LeadCard
Props: { leadId: string, view: 'summary' | 'full', showSLA?: boolean }
Usage: Single lead display with stage badge and next action

### PipelineBoard
Props: { filter: LeadFilter, assignedTo?: string, groupBy?: 'stage' | 'exec' }
Usage: Kanban-style board of leads by intent stage

### SLATimer
Props: { dueAt: Date, level: 'low' | 'medium' | 'high' | 'breached' }
Usage: Countdown timer with urgency color

### InsightsPanel
Props: { count: number, role: UserRole }
Usage: AI-generated daily insights list
`
```

---

### 2. Design Tokens (styling constraints)

```typescript
const designSystem = `
## Design System

Colors:
- Primary: #1A56DB (blue)
- Danger/SLA breach: #E02424 (red)
- Warning/Due soon: #FF5A1F (orange)
- Success/Completed: #057A55 (green)
- Neutral: #6B7280 (gray)

Typography:
- Heading: font-bold text-gray-900
- Body: text-sm text-gray-700
- Label: text-xs font-medium text-gray-500 uppercase

Spacing: Tailwind CSS — p-4, gap-3, rounded-lg, shadow-sm

Component base: Always use shadcn/ui primitives (Card, Badge, Button)
`
```

---

### 3. Business Rules (from YAML — injected via RAG)

```typescript
// Retrieved from YAML knowledge base for the component being generated
const businessRules = `
## Relevant Business Rules

Lead Stage Rules:
- I1: Inquiry — basic interest, no qualification done
- I2: Interest — qualified, shown project info
- I3: Deep Interest — L3 form must be completed before hot/warm/cold tagging

SLA Rules:
- Hot lead: must be contacted within 2 hours of inquiry
- Site visit follow-up: next action must be set within 4 hours post-visit
- No lead should ever have zero "Next Action" — always assign

Role Permissions:
- CRM Executive: can see own leads only
- Manager: can see all team leads
- Super Admin: full visibility
`
```

---

### 4. Similar Existing Component as Example

```typescript
// Show LLM an existing component as a pattern reference
const exampleComponent = `
## Example: LeadCard Component (follow this pattern)

import { Card, CardContent } from "@/components/ui/card"
import { Badge } from "@/components/ui/badge"

interface LeadCardProps {
  leadId: string
  name: string
  stage: 'I1' | 'I2' | 'I3'
  slaStatus: 'ok' | 'warning' | 'breached'
}

export function LeadCard({ leadId, name, stage, slaStatus }: LeadCardProps) {
  return (
    <Card className="p-4 rounded-lg shadow-sm">
      <CardContent>
        <div className="flex justify-between items-center">
          <span className="font-bold text-gray-900">{name}</span>
          <Badge variant={slaStatus === 'breached' ? 'destructive' : 'default'}>
            {stage}
          </Badge>
        </div>
      </CardContent>
    </Card>
  )
}
`
```

---

## Example Generation Requests + Expected Output

### Request 1: Lead Comparison Card

**Developer prompt:**
```
Generate a LeadComparisonCard component that shows two leads
side by side. Each side shows: lead name, intent stage badge,
last contact date, next action, and SLA timer.
Follow our existing LeadCard pattern and design system.
```

**LLM generates:**
```typescript
import { Card, CardContent, CardHeader } from "@/components/ui/card"
import { Badge } from "@/components/ui/badge"
import { SLATimer } from "@/components/crm/SLATimer"

interface LeadCompareItem {
  leadId: string
  name: string
  stage: 'I1' | 'I2' | 'I3'
  lastContact: string
  nextAction: string
  slaDue: Date
  slaLevel: 'low' | 'medium' | 'high' | 'breached'
}

interface LeadComparisonCardProps {
  leadA: LeadCompareItem
  leadB: LeadCompareItem
  onSelectLead?: (leadId: string) => void
}

export function LeadComparisonCard({
  leadA,
  leadB,
  onSelectLead
}: LeadComparisonCardProps) {
  return (
    <div className="grid grid-cols-2 gap-4">
      {[leadA, leadB].map((lead) => (
        <Card
          key={lead.leadId}
          className="p-4 rounded-lg shadow-sm cursor-pointer hover:shadow-md"
          onClick={() => onSelectLead?.(lead.leadId)}
        >
          <CardHeader className="pb-2">
            <div className="flex justify-between items-center">
              <span className="font-bold text-gray-900">{lead.name}</span>
              <Badge>{lead.stage}</Badge>
            </div>
          </CardHeader>
          <CardContent className="space-y-2">
            <div>
              <span className="text-xs font-medium text-gray-500 uppercase">
                Last Contact
              </span>
              <p className="text-sm text-gray-700">{lead.lastContact}</p>
            </div>
            <div>
              <span className="text-xs font-medium text-gray-500 uppercase">
                Next Action
              </span>
              <p className="text-sm text-gray-700">{lead.nextAction}</p>
            </div>
            <SLATimer dueAt={lead.slaDue} level={lead.slaLevel} />
          </CardContent>
        </Card>
      ))}
    </div>
  )
}
```

---

### Request 2: Referral Tracking Widget

**Developer prompt:**
```
Generate a ReferralStatusWidget that shows referral count,
partner name, and conversion status. Badge green if converted,
orange if pending. Follow our design system.
```

**LLM generates a compact widget** with Badge color logic based on status,
following our Tailwind + shadcn patterns — developer just adds the data fetching.

---

## The Generation Workflow

```
Step 1: Developer writes prompt
           ↓
Step 2: System adds context automatically:
        - Component catalog
        - Design tokens
        - Business rules (RAG from YAML)
        - 1-2 similar components as examples
           ↓
Step 3: Qwen2.5-Coder-7B generates component
           ↓
Step 4: Developer reviews output in IDE
           ↓
Step 5: Minor adjustments if needed
           ↓
Step 6: Component added to library
           ↓
Step 7: Component catalog updated (so future generations
        know this component exists)
```

---

## Where Phase 2 Fits in the Development Loop

```
New requirement comes in
    ↓
Developer describes component to LLM
    ↓
LLM generates initial code (Qwen2.5-Coder-7B)
    ↓
Developer reviews + tweaks
    ↓
Component added to library
    ↓
Component catalog YAML updated
    ↓
Phase 1 LLM (Qwen2.5-7B) can now SELECT this component
for users at runtime
```

Phase 1 and Phase 2 feed each other:
every component Phase 2 generates expands the catalog Phase 1 can use.

---

## Tools That Help Phase 2

| Tool | How We Use It |
|---|---|
| **Cursor / VS Code + Continue** | Local Qwen2.5-Coder in IDE for inline generation |
| **Flowise** | Visual workflow for structured generation prompts |
| **Storybook + AI** | Preview generated components before committing |
| **v0.dev** (dev time only) | Cloud-based generation for rapid design exploration — not for production data |
