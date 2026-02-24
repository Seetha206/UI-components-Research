# Local LLM — Generative UI Implementation Guide

## Why Run Local LLMs for Generative UI?

| Benefit | Detail |
|---|---|
| Privacy & Data Security | No user data sent to external servers |
| Cost Predictability | No per-token API fees — fixed hardware cost |
| Low Latency | No network round-trip, inference runs on-premise |
| Full Control | Custom models, fine-tuning, prompt control |
| Offline Capability | Works without internet |
| Compliance | GDPR, HIPAA, CCPA — data never leaves your infra |

---

## Core Infrastructure Stack

```
┌─────────────────────────────────────────────────────┐
│              LOCAL GENUI STACK                      │
├─────────────────────────────────────────────────────┤
│  Frontend (React / Next.js / Vue)                   │
│  → Renders streamed UI components                   │
├─────────────────────────────────────────────────────┤
│  GenUI Middleware (Vercel AI SDK / CopilotKit)      │
│  → Maps tool calls → React components               │
├─────────────────────────────────────────────────────┤
│  API Layer (OpenAI-compatible endpoint)             │
│  → /v1/chat/completions, /v1/embeddings             │
├─────────────────────────────────────────────────────┤
│  Inference Backend                                  │
│  → Ollama (simple) / vLLM (production)              │
│  → LocalAI (full stack)                             │
├─────────────────────────────────────────────────────┤
│  LLM Models (GGUF Q4/Q5/Q8 quantized)              │
│  → Qwen2.5-7B / Mistral-7B / Llama-3.1-8B          │
├─────────────────────────────────────────────────────┤
│  Vector Store (RAG)                                 │
│  → Qdrant / ChromaDB / Weaviate                     │
├─────────────────────────────────────────────────────┤
│  Hardware                                           │
│  → NVIDIA GPU (CUDA) / Apple M-series (Metal)      │
│  → AMD GPU (ROCm)                                   │
└─────────────────────────────────────────────────────┘
```

---

## Inference Backends

### 1. Ollama (Recommended for Getting Started)

Ollama is the most popular tool for local LLM deployment. Built on llama.cpp, it packages model weights, configs, and dependencies into a single Modelfile.

**Supported Models:**
- Llama 3.2, Llama 4
- Mistral, Mixtral
- Qwen2.5, Qwen3
- DeepSeek R1, DeepSeek V3
- Gemma, Phi-4, Kimi-K2.5, GLM-5

**Key Features:**
- OpenAI-compatible REST API (`/v1/chat/completions`)
- Full streaming via Server-Sent Events
- Tool calling support (Mistral, Llama 3.1/3.2, Qwen2.5)
- Vision API for multimodal models
- GPU acceleration: NVIDIA (CUDA), Apple (Metal), AMD (ROCm)
- Runs on macOS, Linux, Windows (WSL2)

**Quick Start:**
```bash
# Install
curl -fsSL https://ollama.com/install.sh | sh

# Pull and run a model
ollama pull qwen2.5:7b
ollama run qwen2.5:7b

# Use OpenAI-compatible API
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5:7b",
    "messages": [{"role": "user", "content": "Show me a sales dashboard"}]
  }'
```

---

### 2. vLLM (Production High-Throughput)

GPU-optimized inference backend for production deployments with continuous batching.

**Best For:**
- High-concurrency production apps (20-500+ concurrent users)
- Maximum token throughput
- Multi-GPU tensor parallelism

**Quick Start:**
```bash
pip install vllm

python -m vllm.entrypoints.openai.api_server \
  --model Qwen/Qwen2.5-7B-Instruct \
  --tensor-parallel-size 2 \
  --port 8000
```

---

### 3. LocalAI (Full AI Stack)

Comprehensive AI stack supporting text, image, and audio generation. Acts as an OpenAI-compatible drop-in for the full API surface.

**Features:**
- LocalAGI for autonomous agents
- LocalRecall for semantic search
- P2P distributed inference
- Multimodal (text + image + audio)

---

### 4. LM Studio (Desktop GUI)

Easy desktop application for running local LLMs with a built-in model library browser. Good for development and testing.

---

## UI Frontends for Local LLMs

### Open WebUI (Most Popular)

Feature-rich self-hosted chat UI designed for Ollama and OpenAI-compatible backends.

**Capabilities:**
- Full chat interface with RAG (9 vector database integrations)
- Web search injection (SearXNG, Brave, DuckDuckGo, etc.)
- Image generation (ComfyUI, AUTOMATIC1111 local)
- Multi-user support with role management
- Model builder via UI
- Docker/Kubernetes deployment
- PWA support for mobile

**Deploy:**
```bash
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```

---

### Langformers (Programmatic Chat UI)

3-line Python chat interface over Ollama and Hugging Face models.

```python
from langformers import create_chat
chat = create_chat(provider="ollama", model="qwen2.5:7b")
chat.start()  # Launches ChatGPT-style web UI
```

---

### text-generation-webui (Oogabooga)

Gradio-based UI with fine-tuning support via QLoRA. Supports: transformers, GPTQ, AWQ, EXL2, GGUF backends.

---

### LibreChat / LobeChat

Full-featured chat UI alternatives with OpenAI-compatible API support, multi-model switching, and plugin systems.

---

## Implementing Tool Calling for Generative UI (Local)

Tool calling is the mechanism that maps LLM decisions to UI component rendering. Supported by: **Mistral, Llama 3.1/3.2, Qwen2.5** via Ollama.

### Example: Show Dashboard Component When User Asks

**Step 1 — Define Tool**
```javascript
const tools = [
  {
    type: "function",
    function: {
      name: "show_sales_dashboard",
      description: "Show the sales dashboard when user asks for sales data, revenue, or pipeline",
      parameters: {
        type: "object",
        properties: {
          timeframe: { type: "string", enum: ["today", "week", "month", "quarter"] },
          metric: { type: "string", enum: ["revenue", "pipeline", "leads", "conversion"] }
        },
        required: ["timeframe", "metric"]
      }
    }
  }
]
```

**Step 2 — Call Local Model with Tool**
```javascript
const response = await fetch("http://localhost:11434/v1/chat/completions", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "qwen2.5:7b",
    messages: [{ role: "user", content: "Show me this week's revenue" }],
    tools: tools,
    stream: true
  })
})
```

**Step 3 — Parse Tool Call, Render Component**
```javascript
if (message.tool_calls) {
  const toolCall = message.tool_calls[0]
  const args = JSON.parse(toolCall.function.arguments)

  if (toolCall.function.name === "show_sales_dashboard") {
    return <SalesDashboard timeframe={args.timeframe} metric={args.metric} />
  }
}
```

---

## RAG Integration for Local Generative UI

RAG connects the LLM to your own data (documents, CRM records, KB articles) for grounded, accurate responses — critical for customer-facing GenUI.

### Stack Options

| Component | Options |
|---|---|
| Vector DB | Qdrant (recommended), ChromaDB, Weaviate, pgvector |
| Embedding Model | bge-small-en-v1.5, multilingual-e5-large (via sentence-transformers) |
| RAG Framework | LlamaIndex, LangChain |
| Orchestration | Flowise (visual), AnythingLLM (simple), custom |

### Flowise (No-Code RAG + GenUI)

Flowise is a visual drag-and-drop tool for building LLM workflows including RAG pipelines. Connects directly to Ollama via OpenAI-compatible API.

```bash
npm install -g flowise
flowise start
# Open http://localhost:3000
```

---

## LangChain with Local LLMs

LangChain supports Ollama natively for building agent-based GenUI workflows:

```python
from langchain_ollama import ChatOllama
from langchain.agents import AgentExecutor, create_tool_calling_agent
from langchain_core.tools import tool

llm = ChatOllama(model="qwen2.5:7b", base_url="http://localhost:11434")

@tool
def show_dashboard(timeframe: str) -> dict:
  """Show CRM dashboard for given timeframe"""
  return {"component": "SalesDashboard", "props": {"timeframe": timeframe}}

agent = create_tool_calling_agent(llm, [show_dashboard], prompt)
executor = AgentExecutor(agent=agent, tools=[show_dashboard])
result = executor.invoke({"input": "Show me today's pipeline"})
# result contains component name + props to render
```

---

## Hardware Requirements for Local GenUI

| Setup | GPU | VRAM | RAM | Concurrent Sessions |
|---|---|---|---|---|
| Developer/Testing | RTX 3080 / RTX 4070 | 12GB | 32GB | 1-3 |
| Small Team | RTX 4090 | 24GB | 64GB | 5-10 |
| Production (min) | 2x RTX 4090 | 48GB | 128GB | 20-30 |
| Production (enterprise) | 4x A6000 or 2x A100 | 192GB / 160GB | 256GB+ | 200-500+ |

### Model VRAM Requirements (Q4 Quantization)

| Model | VRAM | Notes |
|---|---|---|
| Qwen2.5-3B | 3-4GB | Fits any GPU |
| Phi-4-mini 3.8B | 3-4GB | Fits any GPU |
| Qwen2.5-7B | 6-8GB | RTX 3070+ |
| Mistral-7B | 6GB | RTX 3070+ |
| Llama-3.1-8B | 6-8GB | RTX 3070+ |
| Mistral-Nemo-12B | 8-10GB | RTX 3080+ |
| Phi-4-14B | 10-12GB | RTX 3080+ |
| Mistral-Small-24B | 16-18GB | RTX 4090 |
| Qwen2.5-32B | 20-24GB | RTX 4090 |
| DeepSeek-R1-32B | 20-24GB | RTX 4090 |

---

## Model Formats

| Format | Use Case | Runtime |
|---|---|---|
| GGUF (Q4/Q5/Q8) | CPU+GPU, Ollama, llama.cpp | llama.cpp, Ollama |
| GPTQ | GPU-only, fast | AutoGPTQ, text-gen-webui |
| AWQ | GPU-only, efficient | AutoAWQ, vLLM |
| FP16 / BF16 | Full precision, GPU | vLLM, transformers |

---

## Fastest Open Source Models for Local GenUI (2025)

| Rank | Model | Speed | Quality | VRAM |
|---|---|---|---|---|
| 1 | Qwen2.5-7B-Instruct | Fast | High | 6-8GB |
| 2 | Mistral-7B-Instruct | Fastest 7B | Good | 6GB |
| 3 | Gemma-3n-E4B | Ultra-fast | Moderate | 2-3GB |
| 4 | Phi-4-mini | Fast | High reasoning | 3-4GB |
| 5 | Llama-3.1-8B | Fast | High (natural) | 6-8GB |

---

## VS Code Integration (Developer GenUI)

**Continue** — open-source GitHub Copilot alternative using local Ollama:
- Code completion, generation, refactoring, chat
- Supports: qwen2.5-coder, deepseek-coder, codestral, phi-3, codellama

```bash
# Install Continue extension in VS Code
# Then configure ~/.continue/config.json:
{
  "models": [{
    "title": "Qwen2.5 Coder",
    "provider": "ollama",
    "model": "qwen2.5-coder:7b"
  }]
}
```

---

## Sources

- [Medium — Local LLM Hosting Complete Guide 2025](https://medium.com/@rosgluk/local-llm-hosting-complete-2025-guide-ollama-vllm-localai-jan-lm-studio-more-f98136ce7e4a)
- [GitHub — Ollama](https://github.com/ollama/ollama)
- [GitHub — Open WebUI](https://github.com/open-webui/open-webui)
- [Fedora Magazine — Running GenAI Models Locally](https://fedoramagazine.org/running-generative-ai-models-locally-with-ollama-and-open-webui/)
- [Langformers — Chat LLMs Locally](https://blog.langformers.com/chat-llms-locally/)
- [DEV Community — Top Local LLM Tools 2025](https://dev.to/lightningdev123/top-5-local-llm-tools-and-models-in-2025-47o7)
- [Medium — Chat UIs for Local Ollama](https://medium.com/@rosgluk/chat-uis-for-local-ollama-instances-7472cbf54aba)
- [Scrapfly — Guide to Local LLMs](https://scrapfly.io/blog/posts/guide-to-local-llm)
