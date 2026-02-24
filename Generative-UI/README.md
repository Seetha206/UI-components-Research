# Generative UI — Research & Reference

Everything about Generative UI: concepts, LLMs, local implementations, frameworks, and real-world use cases.

---

## Files

| File | Contents |
|---|---|
| [01-core-concepts.md](01-core-concepts.md) | What is GenUI, how it works, 3 patterns, design shift, challenges |
| [02-llms-used.md](02-llms-used.md) | All LLMs (cloud + local) used in GenUI with capabilities comparison |
| [03-local-llm-implementation.md](03-local-llm-implementation.md) | Full local GenUI stack: Ollama, vLLM, Open WebUI, tool calling, RAG, hardware |
| [04-frameworks-and-tools.md](04-frameworks-and-tools.md) | Vercel AI SDK, CopilotKit, AG-UI, A2UI, LangGraph, MCP — with code examples |
| [05-use-cases.md](05-use-cases.md) | Real-world use cases: CRM, e-commerce, healthcare, enterprise, education |
| [architecture.yml](architecture.yml) | Full GenUI architecture in YAML: layers, models, protocols, hardware, latency targets |
| [local-llm-models.yml](local-llm-models.yml) | Every local LLM model with VRAM, context, tool calling, Ollama pull commands, GenUI use cases |

---

## Quick Reference

### 3 GenUI Patterns

```
1. Static GenUI    → Agent selects predefined component (AG-UI)
2. Declarative     → Agent returns UI spec, frontend renders (A2UI)
3. Open-Ended      → Agent generates full UI surface (MCP Apps)
```

### Minimum Local Stack (Dual RTX 4090, ~34GB VRAM)

```
Qwen2.5-3B   → Intent routing        (ollama pull qwen2.5:3b)
Qwen2.5-7B   → Conversation + RAG    (ollama pull qwen2.5:7b)
Mistral-7B   → Dashboard narration   (ollama pull mistral:7b)
Qwen2.5-32B  → Insight generation    (ollama pull qwen2.5:32b)
```

### Core Framework

```
Frontend      → React / Next.js 15
GenUI Layer   → Vercel AI SDK (streamUI) or CopilotKit
Protocol      → AG-UI / A2UI / MCP
LLM Backend   → Ollama (dev) / vLLM (production)
RAG           → Qdrant + bge-small-en-v1.5 or multilingual-e5-large
```

---

## Sources

- [CopilotKit](https://www.copilotkit.ai/generative-ui)
- [Google Research — GenUI](https://research.google/blog/generative-ui-a-rich-custom-visual-interactive-user-experience-for-any-prompt/)
- [Vercel AI SDK](https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces)
- [Nielsen Norman Group](https://www.nngroup.com/articles/generative-ui/)
- [Google A2UI](https://developers.googleblog.com/introducing-a2ui-an-open-project-for-agent-driven-interfaces/)
- [Ollama](https://github.com/ollama/ollama)
- [Open WebUI](https://github.com/open-webui/open-webui)
- [LangChain GenUI](https://docs.langchain.com/langsmith/generative-ui-react)
- [CopilotKit Developer Guide 2026](https://www.copilotkit.ai/blog/the-developer-s-guide-to-generative-ui-in-2026)
