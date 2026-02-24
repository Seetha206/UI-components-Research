# What Are Micro LLMs?

## Definition

"Micro LLM" has no single universal definition. In 2025 industry usage it covers models under approximately 3 billion parameters — small enough to run on mobile devices, single CPUs, or edge hardware without a GPU.

---

## Parameter Taxonomy

| Category | Parameter Range | Hardware Target |
|---|---|---|
| Nano | < 500M | Wearables, MCUs, ultra-edge |
| Micro | 500M – 2B | Mobile phones, Raspberry Pi, CPU-only |
| Small SLM | 2B – 5B | Laptops, mid-range phones, constrained servers |
| Mid-range | 5B – 13B | Desktop GPU, cloud edge |
| Standard | 13B – 70B+ | Data center / multi-GPU |

The strict definition from Sensory (2023) caps "micro" at 100M parameters. In practice, the community — Hugging Face, llama.cpp, Ollama — uses "sub-3B" interchangeably with micro.

**Historical context:** In 2022, crossing 60% on MMLU required ~540B parameters. By 2024, Phi-4-mini (3.8B) reaches 67.3% MMLU. Models at 1B–3B today match the quality of 7B–13B models from 2023.

---

## Why Sub-3B Now

Three forces made micro LLMs viable in 2024–2025:

```
1. Training data quality       Qwen3-1.7B trained on 36T tokens (was 3T in 2022)
2. Architecture improvements   GQA, tied embeddings, MatFormer cut memory without quality loss
3. Quantization maturity       Q4_K_M in llama.cpp retains ~92% quality at 4-bit
```

---

## Benchmark Reference

All instruct variants. Higher is better.

| Model | Params | MMLU | GSM8K | HumanEval | Tool Call |
|---|---|---|---|---|---|
| SmolLM2-135M | 135M | — | — | — | No |
| SmolLM2-360M | 360M | — | — | — | No |
| Qwen2.5-0.5B | 494M | 47.5 | 41.6 | 30.5 | Yes (limited) |
| Qwen3-0.6B | 600M | 52.8 | 59.6 | — | Yes |
| Gemma-3-1B | 1B | 38.8 | 38.4 | — | No |
| OLMo-2-1B | 1B | 40.0 | 68.3 | — | No |
| Llama-3.2-1B | 1.24B | 49.3 | 44.4 | — | Yes |
| MiniCPM-1.2B | 1.2B | 49.6 | 31.8 | 44.5 | No |
| SmolLM2-1.7B | 1.7B | ~45 | 48.2 | — | Yes (27% BFCL) |
| Qwen3-1.7B | 1.7B | 62.6 | 75.4 | 52.7 | Yes |
| Qwen2.5-1.5B | 1.54B | 60.9 | 68.5 | 37.2 | Yes |
| MiniCPM-2.4B | 2.4B | 53.5 | 53.8 | 50.0 | No |
| Gemma-3n-E2B | ~2B eff. | — | — | — | No |
| Llama-3.2-3B | 3.21B | 63.4 | 77.7 | — | Yes |
| Phi-4-mini | 3.8B | 67.3 | 88.6 | 68.3 | Yes (native) |
| TinyLlama-1.1B | 1.1B | 26.0 | 2.8 | — | No |

**Benchmark notes:**
- **MMLU** — 57 academic subjects, measures broad knowledge
- **GSM8K** — 8,500 grade-school math problems, measures reasoning
- **HumanEval** — 164 Python coding problems
- **BFCL** — Berkeley Function Calling Leaderboard, authoritative tool calling benchmark
- TinyLlama is included as a historical baseline only — superseded by all 2024 models

---

## Tool Calling at Sub-3B Scale

Tool calling became a first-class feature at this size class in 2024:

```
Reliable (production use):
  Llama-3.2-3B-Instruct     Zero-shot single/parallel/nested/multi-turn
  Qwen3-1.7B                Improved agentic, dual thinking/non-thinking mode
  Qwen2.5-1.5B-Instruct     Hermes-style via tokenizer_config.json
  Phi-4-mini                Native <|tool|> format, strongest in class

Functional (limited):
  SmolLM2-1.7B              27% on BFCL V4 — works for simple, single tools
  Qwen2.5-0.5B              Works with explicit prompting, not reliable for complex calls
  Llama-3.2-1B              Trained for tool use; less reliable than 3B

Not trained:
  Gemma-3-1B                No native tool calling support
  OLMo-2-1B                 Research model, no tool calling fine-tuning
  TinyLlama-1.1B            No
```

**Rule of thumb:** For reliable tool calling at sub-3B, use Llama-3.2-3B or Qwen3-1.7B. Below 1B, treat tool calling as experimental.

---

## License Summary

| License | Models | Commercial Use |
|---|---|---|
| Apache 2.0 | Qwen family, SmolLM2, OLMo-2, MiniCPM | Unrestricted |
| MIT | Phi-4-mini | Unrestricted |
| Meta Llama 3.2 License | Llama-3.2-1B/3B | Allowed (with terms) |
| Gemma License | Gemma-3-1B, Gemma-3n | Allowed (permissive) |

---

## Sources

- [Qwen2.5 Technical Report (arXiv:2412.15115)](https://arxiv.org/pdf/2412.15115)
- [Qwen3 Technical Report (arXiv:2505.09388)](https://arxiv.org/pdf/2505.09388)
- [Phi-4-mini Technical Report (arXiv:2503.01743)](https://arxiv.org/html/2503.01743v1)
- [Gemma 3 Technical Report (arXiv:2503.19786)](https://arxiv.org/html/2503.19786v1)
- [Llama 3.2 Model Card](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct)
- [SmolLM2 Paper (arXiv:2502.02737)](https://arxiv.org/abs/2502.02737)
- [OLMo-2 Paper (arXiv:2501.00656)](https://arxiv.org/pdf/2501.00656)
- [MiniCPM Technical Report (arXiv:2404.06395)](https://arxiv.org/html/2404.06395v1)
- [Berkeley Function Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)
- [Micro LLM definition — Sensory](https://medium.com/sensory-perspectives/small-language-models-slm-large-language-models-llm-or-micro-llm-mlm-27145a88e725)
