# Micro LLM Analysis

Sub-3B parameter models for on-device and edge inference — covering model selection, benchmarks, deployment, and how they fit into SellBot 2.0.

---

## Files

| File | Contents |
|---|---|
| [01-what-are-micro-llms.md](01-what-are-micro-llms.md) | Definition, taxonomy, benchmark reference, tool calling capability at sub-3B scale |
| [02-micro-llm-models.md](02-micro-llm-models.md) | Full model catalog: specs, VRAM, benchmarks, Ollama pull commands |
| [03-sellbot-use-cases.md](03-sellbot-use-cases.md) | Where micro LLMs fit in SellBot 2.0 — Sales Partner app, WhatsApp routing, offline use |
| [04-on-device-deployment.md](04-on-device-deployment.md) | Deployment on Android, iOS, CPU-only servers, browser (WebGPU), Raspberry Pi |
| [micro-llm-stack.yml](micro-llm-stack.yml) | YAML config: model specs, deployment targets, quantization formats |

---

## Why Micro LLMs

```
Standard LLM stack (SellBot 2.0 backend):          Micro LLM addition:
─────────────────────────────────────────           ─────────────────────────────────────
Qwen2.5-3B   → routing    (server)                  Qwen3-1.7B   → on-device routing
Qwen2.5-7B   → decisions  (server)                  Qwen3-0.6B   → WhatsApp pre-screen
Mistral-7B   → narration  (server)                  Gemma-3n-E2B → Sales Partner app
Qwen2.5-32B  → insights   (server)                  Llama-3.2-1B → offline fallback
```

Micro LLMs enable:
- **Offline CRM** — Sales Partners in low-connectivity areas
- **<100ms routing** — Pre-screen WhatsApp intent before hitting the server
- **Mobile app** — On-device inference, no round-trip latency
- **Privacy** — Sensitive lead data never leaves the device

---

## Model Tiers (Sub-3B)

```
Tier       Params       VRAM (Q4)   Representative Models
──────     ────────     ─────────   ──────────────────────────────────
Nano       < 500M       < 0.5 GB    SmolLM2-135M, SmolLM2-360M, Qwen2.5-0.5B
Micro      500M – 2B    0.5–2 GB    Qwen3-1.7B, Qwen2.5-1.5B, Llama-3.2-1B
Small      2B – 3B      1.5–2.5 GB  Llama-3.2-3B, MiniCPM-2.4B, Gemma-3n-E2B
Border     3B – 4B      2–3 GB      Phi-4-mini (3.8B) — strongest in class
```

---

## Quick Model Picks

```
Best tool calling sub-3B    → Llama-3.2-3B-Instruct or Qwen3-1.7B
Best math reasoning sub-3B  → Phi-4-mini (3.8B, GSM8K 88.6%)
Best for mobile (Android)   → Gemma-3n-E2B (2 GB RAM footprint)
Best for CPU-only server     → Qwen3-0.6B Q4_K_M (Ollama)
Best for offline routing     → Qwen3-1.7B or Llama-3.2-1B
Fully open (data + weights)  → OLMo-2-1B (Apache 2.0)
```

---

## Relation to SellBot 2.0

Micro LLMs are not a replacement for the 7B/32B stack — they are a **first tier** and a **fallback**:

- Server pipeline stays as-is (3B → 7B → 32B)
- Micro LLMs intercept at the **edge** before the server call
- If server is unreachable, micro LLMs keep core CRM functions alive

See [03-sellbot-use-cases.md](03-sellbot-use-cases.md) for the full design.
