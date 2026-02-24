# Generative UI — Frameworks & Tools

## Landscape Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                  GENUI FRAMEWORK LANDSCAPE                      │
├──────────────────────┬──────────────────────────────────────────┤
│ PROTOCOL LAYER       │ AG-UI, A2UI, MCP, Open-JSON-UI          │
├──────────────────────┼──────────────────────────────────────────┤
│ FRAMEWORK LAYER      │ CopilotKit, Vercel AI SDK, LangGraph    │
│                      │ Tambo SDK, Thesys React SDK             │
├──────────────────────┼──────────────────────────────────────────┤
│ RUNTIME LAYER        │ React Server Components, Next.js 15     │
│                      │ Streaming (SSE), WebSockets             │
├──────────────────────┼──────────────────────────────────────────┤
│ LLM LAYER            │ OpenAI / Claude / Gemini (cloud)        │
│                      │ Ollama / vLLM / LocalAI (local)         │
└──────────────────────┴──────────────────────────────────────────┘
```

---

## 1. Vercel AI SDK

**The most widely adopted GenUI SDK for JavaScript/TypeScript.**

- **License**: Open source (Apache 2.0)
- **Languages**: TypeScript
- **Frameworks**: Next.js, React, Vue, Svelte, Node.js
- **Current version**: AI SDK 5.0

### Core Functions

| Function | Purpose |
|---|---|
| `streamUI` | Stream React Server Components from LLM tool calls |
| `streamText` | Stream raw text from LLMs |
| `streamObject` | Stream structured JSON objects |
| `createStreamableUI` | Create streaming UI primitives |
| `createStreamableValue` | Create streaming value primitives |

### How streamUI Works

```typescript
import { streamUI } from 'ai/rsc'
import { openai } from '@ai-sdk/openai'
import { z } from 'zod'

const result = await streamUI({
  model: openai('gpt-4o'),
  prompt: 'Show me the sales dashboard for this week',
  tools: {
    show_dashboard: {
      description: 'Display the sales dashboard component',
      parameters: z.object({
        timeframe: z.enum(['today', 'week', 'month']),
        metric: z.enum(['revenue', 'pipeline', 'leads'])
      }),
      generate: async function* ({ timeframe, metric }) {
        yield <LoadingSpinner />          // shown while fetching
        const data = await fetchData(timeframe, metric)
        return <SalesDashboard data={data} />  // final component
      }
    }
  }
})
```

### AI SDK 5.0 — New Features

- **`message.parts` array** with typed tool parts: `tool-${toolName}`
- Conditional rendering: show custom component for success, fallback UI for loading/error
- Unified model interface across 20+ providers
- MCP (Model Context Protocol) support built-in

### Quick Start

```bash
npx create-next-app --example \
  https://github.com/vercel-labs/ai-sdk-preview-rsc-genui
```

**Note**: `streamUI` (RSC) is experimental. For production, use AI SDK UI with `useChat` + `parts` rendering.

---

## 2. CopilotKit

**Open-source framework for building agentic UI and Generative UI. The company behind AG-UI Protocol.**

- **License**: MIT
- **Stars**: 17k+ GitHub stars
- **Adopted by**: 10%+ of Fortune 500s, leading AI startups
- **Protocols**: AG-UI, A2UI, MCP

### What It Does

CopilotKit bridges your app's frontend (state, UI, logic) with any AI backend — LLM direct, LangChain, LangGraph, or emerging protocols.

### Key Features

| Feature | Description |
|---|---|
| Chat UI | React chat interface with streaming, tool calls, agent responses |
| Backend Tool Rendering | Agents call backend tools that return UI components |
| Generative UI | Agents generate and update UI at runtime |
| Shared State | Synchronized state between agents and UI components |
| Human-in-the-Loop | Agent pauses for user input/confirmation before continuing |

### Quick Start

```bash
# New project
npx copilotkit@latest create my-copilot-app

# Existing project
npm install @copilotkit/react-ui @copilotkit/react-core
```

### Usage Example

```tsx
import { CopilotKit, CopilotChat } from '@copilotkit/react-ui'
import { useCopilotAction } from '@copilotkit/react-core'

function App() {
  useCopilotAction({
    name: "show_lead_card",
    description: "Show lead details card when user asks about a lead",
    parameters: [
      { name: "leadId", type: "string", required: true }
    ],
    render: ({ leadId }) => <LeadCard id={leadId} />
  })

  return (
    <CopilotKit runtimeUrl="/api/copilotkit">
      <CopilotChat />
    </CopilotKit>
  )
}
```

---

## 3. AG-UI Protocol

**Open protocol standardizing how agents communicate with user interfaces.**

- Built by CopilotKit
- Adopted by: Google, LangChain, AWS, Microsoft, Mastra, PydanticAI
- Acts as the bidirectional runtime interaction layer (agent ↔ app)
- Works uniformly across A2UI, MCP Apps, Open-JSON-UI, custom specs

### AG-UI Pattern (Static Generative UI)

```
Agent receives user message
  ↓
Agent decides which predefined UI component to show
  ↓
Agent sends component name + data via AG-UI event stream
  ↓
Frontend renders the predefined component with agent-provided data
  ↓
User interacts → state streamed back to agent
```

---

## 4. Google A2UI

**Open project from Google for agent-driven interfaces — cross-platform, interoperable.**

- Designed for **declarative generative UI**
- Agents return structured UI specs (cards, lists, forms)
- Frontend renders within its own constraints and styling
- Day-zero compatibility with AG-UI (CopilotKit collaboration)

**A2UI Use Case:**
Agent returns:
```json
{
  "type": "card",
  "title": "Lead: Ramesh Kumar",
  "fields": [
    { "label": "Intent Stage", "value": "I2 — Interest" },
    { "label": "Next Action", "value": "Schedule site visit" },
    { "label": "SLA Due", "value": "2025-03-01 10:00 AM" }
  ],
  "actions": [
    { "label": "Call Now", "action": "call_lead" },
    { "label": "Reschedule", "action": "reschedule_visit" }
  ]
}
```
Frontend renders this as a styled card matching brand guidelines.

---

## 5. LangGraph + Generative UI

**LangChain's agent framework with React hook-based Generative UI.**

- `useStream()` React hook enables Generative UI from LangGraph agents
- Agents go beyond text and generate rich UI components
- UI adapts based on conversation flow and AI responses

```typescript
import { useStream } from "@langchain/langgraph-sdk/react"

function Dashboard() {
  const { values } = useStream({
    apiUrl: "http://localhost:8000",
    assistantId: "crm-agent",
    messagesKey: "messages"
  })

  // values contains structured output that maps to components
  return values.component === "SalesDashboard"
    ? <SalesDashboard data={values.data} />
    : <ChatMessage content={values.text} />
}
```

---

## 6. Tambo SDK

**Fullstack solution for adding Generative UI to existing React apps.**

- React SDK + backend that handles conversation state and agent execution
- Designed for adding GenUI to existing products (not greenfield)
- GitHub: `tambo-ai/tambo`

---

## 7. Thesys React SDK

**Turns LLM responses into real-time user interfaces.**

- Converts structured LLM output directly into rendered React UI
- Handles streaming and real-time updates
- Suitable for AI-native product teams

---

## 8. llm-ui (React LLM UI Library)

**Build interactive React UIs for LLM outputs.**

- Handles markdown rendering, code blocks, streaming text display
- Pluggable component system for custom LLM response UI
- LogRocket covered: Build interactive React UIs for LLM outputs

---

## Protocol Comparison

| Protocol | Control | Freedom | Best For |
|---|---|---|---|
| AG-UI | Frontend owns UI | Agent selects + fills component | Branded enterprise apps |
| A2UI / Open-JSON-UI | Shared | Agent returns UI spec, frontend renders | Flexible product surfaces |
| MCP Apps | Agent owns | Agent returns full UI surface | Exploratory tools |

---

## Framework Comparison

| Framework | Language | License | Local LLM Support | Best For |
|---|---|---|---|---|
| Vercel AI SDK | TypeScript | Apache 2.0 | Yes (via Ollama adapter) | Next.js apps, streaming |
| CopilotKit | TypeScript | MIT | Yes | Agentic full-stack apps |
| LangGraph | Python/TS | MIT | Yes (Ollama) | Complex agent workflows |
| Tambo | TypeScript | MIT | Partial | Existing React apps |
| Flowise | TypeScript | Apache 2.0 | Yes (Ollama) | No-code RAG + GenUI |
| AnythingLLM | TypeScript | MIT | Yes (Ollama) | Simple team AI deployment |

---

## Sources

- [Vercel — AI SDK 3.0 with Generative UI](https://vercel.com/blog/ai-sdk-3-generative-ui)
- [Vercel AI SDK — Generative UI Docs](https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces)
- [Vercel AI SDK — streamUI Reference](https://ai-sdk.dev/docs/reference/ai-sdk-rsc/stream-ui)
- [GitHub — Vercel GenUI Template](https://github.com/vercel-labs/ai-sdk-preview-rsc-genui)
- [CopilotKit — Official Site](https://www.copilotkit.ai/)
- [GitHub — CopilotKit](https://github.com/CopilotKit/CopilotKit)
- [GitHub — CopilotKit Generative UI Examples](https://github.com/CopilotKit/generative-ui)
- [CopilotKit — Developer's Guide to GenUI 2026](https://www.copilotkit.ai/blog/the-developer-s-guide-to-generative-ui-in-2026)
- [Google Developers — A2UI](https://developers.googleblog.com/introducing-a2ui-an-open-project-for-agent-driven-interfaces/)
- [LangChain — Generative UI with LangGraph](https://docs.langchain.com/langsmith/generative-ui-react)
- [GitHub — Tambo SDK](https://github.com/tambo-ai/tambo)
- [DEV Community — Thesys React SDK](https://dev.to/anmolbaranwal/thesys-react-sdk-turn-llm-responses-into-real-time-user-interfaces-30d5/)
