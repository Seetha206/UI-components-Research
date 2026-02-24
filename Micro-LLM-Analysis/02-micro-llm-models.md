# Micro LLM Model Catalog

Full specs for all sub-3B (and borderline 3.8B) models relevant to edge and on-device deployment.

---

## Qwen Family (Alibaba — Apache 2.0)

### Qwen3-0.6B
Best sub-1B model with tool calling support.

| Spec | Value |
|---|---|
| Parameters | 600M |
| Context | 32K tokens (extendable via YaRN) |
| VRAM BF16 | ~1.2 GB |
| VRAM Q4_K_M | ~0.4 GB |
| Architecture | 28 layers, GQA (16Q/8KV heads), tied embeddings |
| Tool calling | Yes (improved agentic) |
| Languages | 119 |
| License | Apache 2.0 |
| Training tokens | 36T |

**Benchmarks:** MMLU 52.8 / GSM8K 59.6 / EvalPlus 36.2

**Thinking mode:** Dual-mode — `/think` activates chain-of-thought, `/no_think` gives direct fast responses.

```bash
ollama pull qwen3:0.6b
```

---

### Qwen3-1.7B
Recommended micro LLM workhorse — best balance of quality and footprint.

| Spec | Value |
|---|---|
| Parameters | 1.7B |
| Context | 32K tokens (extendable) |
| VRAM BF16 | ~3.4 GB |
| VRAM Q4_K_M | ~1.1 GB |
| Architecture | 28 layers, GQA, tied embeddings |
| Tool calling | Yes |
| Languages | 119 |
| License | Apache 2.0 |

**Benchmarks:** MMLU 62.6 / GSM8K 75.4 / EvalPlus 52.7

Matches Qwen2.5-3B performance on most benchmarks at 1.7B parameters.

```bash
ollama pull qwen3:1.7b
```

---

### Qwen2.5-0.5B-Instruct
Smallest model with 128K context. Good for pure routing/classification.

| Spec | Value |
|---|---|
| Parameters | 494M |
| Context | 128K tokens |
| VRAM Q4_K_M | ~0.35 GB |
| Tool calling | Yes (limited, Hermes-style) |
| License | Apache 2.0 |

**Benchmarks:** MMLU 47.5 / GSM8K 41.6 / HumanEval 30.5

```bash
ollama pull qwen2.5:0.5b
```

---

### Qwen2.5-1.5B-Instruct
Reliable tool calling at sub-2B. Production-ready for routing tasks.

| Spec | Value |
|---|---|
| Parameters | 1.54B |
| Context | 128K tokens |
| VRAM BF16 | ~3.1 GB |
| VRAM Q4_K_M | ~1.0 GB |
| Tool calling | Yes (Hermes-style) |
| License | Apache 2.0 |

**Benchmarks:** MMLU 60.9 / GSM8K 68.5 / HumanEval 37.2

```bash
ollama pull qwen2.5:1.5b
```

---

## Llama Family (Meta — Llama 3.2 Community License)

### Llama-3.2-1B-Instruct

| Spec | Value |
|---|---|
| Parameters | 1.24B |
| Context | 128K tokens (BF16) / 8K (quantized) |
| VRAM BF16 | ~2.5 GB |
| VRAM INT4 | ~0.7 GB |
| Tool calling | Yes (zero-shot, single/parallel/nested/multi-turn) |
| License | Llama 3.2 Community License |

**Benchmarks:** MMLU 49.3 / GSM8K 44.4

Note: Quantized variant reduces context to 8K tokens and model size by 56%.

```bash
ollama pull llama3.2:1b
```

---

### Llama-3.2-3B-Instruct
Recommended for reliable tool calling at minimum footprint.

| Spec | Value |
|---|---|
| Parameters | 3.21B |
| Context | 128K tokens (BF16) / 8K (quantized) |
| VRAM BF16 | ~6.4 GB |
| VRAM INT4 | ~1.8 GB |
| Tool calling | Yes — explicit fine-tuning, most reliable sub-3B |
| License | Llama 3.2 Community License |

**Benchmarks:** MMLU 63.4 / GSM8K 77.7

```bash
ollama pull llama3.2:3b
```

---

## Gemma Family (Google — Gemma License, permissive)

### Gemma-3-1B
Lightest Gemma — text only, no tool calling. Best for mobile classification.

| Spec | Value |
|---|---|
| Parameters | 1B |
| Context | 32K tokens |
| VRAM BF16 | ~2.0 GB (weights) + ~0.9 GB KV at 32K context |
| VRAM INT4 | ~0.5 GB |
| Vision | No (text only) |
| Tool calling | No |
| License | Gemma (permissive commercial) |

**Benchmarks:** MMLU 38.8 / GSM8K 38.4 / MBPP 46.0

QAT (quantization-aware trained) variants available from Google for further efficiency.

```bash
ollama pull gemma3:1b
```

---

### Gemma-3n-E2B
Multimodal on-device model — designed for phones. Uses MatFormer + PLE architecture.

| Spec | Value |
|---|---|
| Total parameters | ~5–6B |
| Effective memory (accelerator) | ~2 GB (PLE offloads embeddings to CPU) |
| Context | 32K tokens |
| GPU RAM required | ~2 GB |
| Vision | Yes (MobileNet-v5 based) |
| Audio | Yes |
| Tool calling | No |
| License | Gemma (permissive commercial) |

**Architecture note:** Per-Layer Embeddings (PLE) keep only ~2B core weights in GPU/NPU memory. The remaining embedding parameters compute on CPU. Enables multimodal inference at phone RAM budgets.

```bash
ollama pull gemma3n:e2b
```

---

## Phi Family (Microsoft — MIT)

### Phi-4-mini
Strongest benchmark scores in the sub-4B class. Best tool calling after Llama-3.2-3B.

| Spec | Value |
|---|---|
| Parameters | 3.8B |
| Context | 128K tokens |
| Architecture | Dense decoder, GQA, LongRoPE |
| VRAM BF16 | ~7.6 GB |
| VRAM Q4_K_M | ~2.4 GB |
| VRAM ONNX INT4 | ~1.78 GB |
| Tool calling | Yes (native `<\|tool\|>` format) |
| Languages | 24 |
| License | MIT |
| Training tokens | 5T |

**Benchmarks:** MMLU 67.3 / GSM8K 88.6 / HumanEval+ 68.3 / BigBench Hard 70.4

GSM8K score of 88.6% is competitive with models 5–10× larger.

```bash
ollama pull phi4-mini
```

---

## SmolLM2 Family (Hugging Face — Apache 2.0)

Extreme edge models. 135M and 360M for MCU/wearable targets; 1.7B for mobile.

| Model | Params | VRAM BF16 | Context | Tool Call | Best Use |
|---|---|---|---|---|---|
| SmolLM2-135M | 135M | ~0.27 GB | 8K | No | MCUs, wearables |
| SmolLM2-360M | 360M | ~0.72 GB | 8K | No | Raspberry Pi, Cortex-M |
| SmolLM2-1.7B | 1.7B | ~3.4 GB | 8K (16K variant available) | 27% BFCL | Mobile, browser |

**SmolLM2-1.7B benchmarks:** GSM8K 48.2 / IFEval 56.7 / MT-Bench 6.13

Outperforms Llama-3.2-1B and Qwen2.5-1.5B on instruction following benchmarks.

```bash
ollama pull smollm2:1.7b
```

---

## MiniCPM Family (OpenBMB/Tsinghua — Apache 2.0)

### MiniCPM-2.4B

| Spec | Value |
|---|---|
| Non-embedding parameters | 2.44B |
| VRAM BF16 | ~4.8 GB |
| VRAM Q4_K_M | ~1.5 GB |
| Tool calling | No (base) |
| License | Apache 2.0 |

**Benchmarks:** MMLU 53.5 / GSM8K 53.8 / HumanEval 50.0

---

### MiniCPM3-4B
Adds tool calling + code interpreter. Outperforms Phi-3.5-mini and GPT-3.5-Turbo on several benchmarks.

| Spec | Value |
|---|---|
| Parameters | ~4B |
| Context | 32K tokens |
| Tool calling | Yes (explicit fine-tuning) |
| Code interpreter | Yes (built-in) |
| License | Apache 2.0 |

---

### MiniCPM-V 4.0 (Multimodal)
On-device multimodal. First-token latency <2s on iPhone 16 Pro Max.

| Spec | Value |
|---|---|
| Architecture | SigLIP2-400M + MiniCPM4-3B |
| OpenCompass average | 69.0 (beats GPT-4.1-mini) |
| iPhone 16 Pro Max throughput | >17 tokens/s |
| License | Apache 2.0 |

---

## OLMo-2-1B (Allen Institute for AI — Apache 2.0)

The only fully open model in this tier — open weights, training data, training code, and evaluation infrastructure.

| Spec | Value |
|---|---|
| Parameters | 1B |
| Training tokens | 4T |
| VRAM BF16 | ~2 GB |
| Tool calling | No |
| License | Apache 2.0 |

**Benchmarks (OLMo-2-0425-1B-Instruct):** MMLU 40.0 / GSM8K 68.3 / IFEval 70.1

Outperforms Gemma-3-1B and Llama-3.2-1B on its evaluation suite.

```bash
# HuggingFace only (not yet on Ollama)
# allenai/OLMo-2-0425-1B-Instruct
```

---

## VRAM Quick Reference

| Model | BF16 | Q8 | Q4_K_M |
|---|---|---|---|
| SmolLM2-135M | 0.27 GB | 0.14 GB | 0.07 GB |
| SmolLM2-360M | 0.72 GB | 0.36 GB | 0.18 GB |
| Qwen2.5-0.5B | 1.0 GB | 0.5 GB | 0.35 GB |
| Qwen3-0.6B | 1.2 GB | 0.6 GB | 0.4 GB |
| Gemma-3-1B | 2.0 GB | 1.0 GB | 0.5 GB |
| OLMo-2-1B | 2.0 GB | 1.0 GB | — |
| Llama-3.2-1B | 2.5 GB | 1.25 GB | 0.7 GB |
| SmolLM2-1.7B | 3.4 GB | 1.7 GB | 1.1 GB |
| Qwen3-1.7B | 3.4 GB | 1.7 GB | 1.1 GB |
| Qwen2.5-1.5B | 3.1 GB | 1.55 GB | 1.0 GB |
| MiniCPM-2.4B | 4.8 GB | 2.4 GB | 1.5 GB |
| Gemma-3n-E2B | — | ~2.0 GB (eff.) | — |
| Llama-3.2-3B | 6.4 GB | 3.2 GB | 1.8 GB |
| Phi-4-mini | 7.6 GB | 3.8 GB | 2.4 GB |

Note: Add KV cache on top of weights. At 32K context, Gemma-3-1B adds ~0.9 GB KV cache. Llama-3.2 quantized variants cap context at 8K, significantly reducing KV overhead.
