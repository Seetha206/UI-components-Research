# On-Device Deployment

How to run micro LLMs on Android, iOS, CPU-only servers, browser, and Raspberry Pi.

---

## Frameworks Overview

| Framework | Best For | Platforms | Model Format |
|---|---|---|---|
| llama.cpp / Ollama | CPU servers, local dev, Raspberry Pi | Linux, macOS, Windows, Android JNI | GGUF |
| ExecuTorch (Meta) | Mobile production (iOS + Android) | iOS, Android, Arm | ExecuTorch .pte |
| MLC-LLM / WebLLM | Multi-platform + browser (WebGPU) | Android, iOS, Web, Desktop | MLC compiled |
| ONNX Runtime Mobile | Cross-platform, Qualcomm NPU | Android, iOS, Windows | ONNX INT4 |
| MediaPipe LLM API | Gemma on Android/iOS | Android, iOS | Task API format |
| ExecuTorch + KleidiAI | Arm v9 CPU performance | Android (Snapdragon) | .pte with Arm backend |

---

## Android

### Recommended: ExecuTorch (for production apps)

ExecuTorch 1.0 GA shipped October 2025. In production across Meta's Instagram, WhatsApp, Messenger, and Facebook (billions of users).

```
Hardware backends supported:
- Qualcomm Hexagon NPU (via QNN backend)
- Arm KleidiAI (i8mm ISA, Cortex-A9x — +20-30% speedup on Snapdragon)
- Vulkan (Mali GPU, Adreno GPU)
- XNNPACK (CPU fallback)
```

**Representative throughput:**
- Samsung Galaxy S25 Ultra: ~91 tokens/s
- Snapdragon 8 Gen 3 (general): 40–70 tokens/s for 1B models

**Steps:**
```
1. Export model from HuggingFace → ExecuTorch .pte format
2. Use ExecuTorch Android SDK (Java/Kotlin API)
3. Select backend at runtime: QNN (Snapdragon) → KleidiAI (Arm CPU) → XNNPACK (fallback)
4. 80%+ of popular edge LLMs on HuggingFace work out of the box
```

---

### Alternative: MLC-LLM (for multi-platform code reuse)

```bash
# Install MLC-LLM
pip install mlc-llm

# Convert model to MLC format
mlc_llm convert_weight ./qwen3-1.7b \
  --quantization q4f16_1 \
  --output ./qwen3-1.7b-mlc

# Run Android APK generation
mlc_llm package --device android --model qwen3-1.7b-mlc
```

MLC-LLM compiles one model for Android, iOS, WebGPU, and desktop GPU from the same source.

---

### Quick test: llama.cpp via JNI

```bash
# Build for Android (NDK required)
cmake .. -DCMAKE_TOOLCHAIN_FILE=$NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-28 \
  -DGGML_BACKEND_DL=ON

# Deploy GGUF model to device
adb push qwen3-1.7b-q4_k_m.gguf /data/local/tmp/
adb push llama-cli /data/local/tmp/
adb shell /data/local/tmp/llama-cli -m /data/local/tmp/qwen3-1.7b-q4_k_m.gguf \
  -p "Classify this intent: Show my leads"
```

---

## iOS

### Recommended: ExecuTorch + Core ML / Metal

```
Backend priority on Apple Silicon:
1. Core ML (Apple Neural Engine on-chip)
2. Metal (GPU)
3. CPU fallback
```

**Representative throughput:**
- iPhone 17 Pro: ~136 tokens/s (Cactus v1 benchmarks)
- Qwen3-0.6B INT8: ~60–70 tokens/s
- iPhone 16 Pro Max (MiniCPM-V 4.0): >17 tokens/s

```swift
// ExecuTorch iOS Swift API
import ExecuTorch

let model = try Module(fileAtPath: "qwen3-1.7b.pte")
let output = try model.forward(with: tokenizedInput)
```

---

### Alternative: llama.cpp Metal backend

```bash
# Build for iOS (Metal backend auto-detected on Apple Silicon)
cmake .. -DLLAMA_METAL=ON
make -j8

# Model runs on iPhone GPU via Metal
```

---

## CPU-Only Servers (Backend Fallback)

When the main GPU server is unavailable, a CPU-only fallback can run micro LLMs for routing and simple responses.

### Ollama (Recommended for ease of use)

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull models
ollama pull qwen3:0.6b      # routing fallback
ollama pull qwen3:1.7b      # decision fallback

# Run as service
ollama serve
```

**CPU throughput (Q4_K_M) on modern server CPUs (AMD EPYC / Intel Xeon):**

| Model | Tokens/s (approximate) |
|---|---|
| Qwen3-0.6B | 30–60 tokens/s |
| Qwen3-1.7B | 15–35 tokens/s |
| Llama-3.2-1B | 20–50 tokens/s |
| Llama-3.2-3B | 10–30 tokens/s |

---

### llama.cpp Direct (Lower overhead)

```bash
# Download
git clone https://github.com/ggerganov/llama.cpp
cmake -B build && cmake --build build --config Release -j8

# Run model
./build/bin/llama-cli \
  -m qwen3-1.7b-q4_k_m.gguf \
  -n 256 \
  --threads 8 \
  -p "Classify this: [message]"
```

---

## Browser (WebGPU)

### WebLLM (MLC-AI)

WebGPU shipped in Chrome 113 (desktop) and Chrome 121 (Android). Safari 26 adds iOS support.

```javascript
import * as webllm from "@mlc-ai/web-llm";

// Initialize model (downloads and caches in browser)
const engine = await webllm.CreateMLCEngine(
  "SmolLM2-1.7B-Instruct-q4f16_1-MLC",
  { initProgressCallback: (p) => console.log(p.text) }
);

// Generate
const reply = await engine.chat.completions.create({
  messages: [{ role: "user", content: "Classify this intent: Show my leads" }],
});
```

**Supported models in WebLLM:** SmolLM2, Qwen2 family, Llama 3, Phi 3, Gemma, Mistral

**Performance:** ~80% of native GPU throughput. Typical sub-3B: 27–35 ms/token on desktop Chrome.

**Use case for SellBot 2.0:** Browser-based Sales Partner portal offline capability without a native app.

---

## Raspberry Pi / Edge Linux

### llama.cpp on Raspberry Pi 5

```bash
# Build (Raspberry Pi 5 — ARM Cortex-A76, 8 GB RAM recommended)
git clone https://github.com/ggerganov/llama.cpp && cd llama.cpp
cmake -B build -DGGML_NATIVE=ON
cmake --build build --config Release -j4

# Download model
wget https://huggingface.co/bartowski/Qwen3-0.6B-GGUF/resolve/main/Qwen3-0.6B-Q4_K_M.gguf

# Run
./build/bin/llama-cli -m Qwen3-0.6B-Q4_K_M.gguf -n 128 --threads 4 -p "Intent:"
```

**Throughput on Raspberry Pi 5:**

| Model | Tokens/s |
|---|---|
| SmolLM2-360M Q4 | >20 tokens/s |
| Qwen3-0.6B Q4_K_M | ~15 tokens/s |
| Qwen3-1.7B Q4_K_M | ~7 tokens/s |
| Llama-3.2-3B Q4 | ~3 tokens/s |

BitNet ternary models (Q1.58 bpw) run at ~8 tokens/s with very low memory footprint — suitable for Raspberry Pi 4 with 4 GB RAM.

---

## Quantization Guide

| Format | Bits/weight | Quality retention | Best use case |
|---|---|---|---|
| BF16 | 16 | 100% (baseline) | Development, GPU testing |
| INT8 / Q8_0 | 8 | ~99% | High-end mobile, server GPU |
| Q4_K_M (GGUF) | ~4.5 avg | ~92% | **CPU inference — recommended default** |
| IQ4_XS (GGUF) | ~4.46 | ~93% | Slightly smaller than Q4_K_M |
| AWQ | 4 | ~95% | GPU inference, quality priority |
| INT4 (ExecuTorch) | 4 | ~90–93% | **Mobile NPU — recommended for Android/iOS** |
| Q1.58 / BitNet | 1.58 | Task-dependent | Ultra-constrained CPU, MCU |

**Rules of thumb:**
- CPU inference (Ollama, llama.cpp): use `Q4_K_M` GGUF
- Mobile NPU (ExecuTorch, ONNX): use `INT4` with group-size 32
- Mobile GPU (Metal, Vulkan): use `AWQ` or `Q4F16` (MLC format)
- Browser (WebGPU): use `q4f16_1` (WebLLM format)

---

## Model Format by Framework

| Framework | Format | Convert from |
|---|---|---|
| Ollama / llama.cpp | GGUF (Q4_K_M) | HuggingFace safetensors → `llama.cpp convert_hf_to_gguf.py` |
| ExecuTorch | .pte | HuggingFace safetensors → ExecuTorch export API |
| MLC-LLM / WebLLM | MLC compiled | HuggingFace safetensors → `mlc_llm convert_weight` |
| ONNX Runtime | .onnx INT4 | HuggingFace → Optimum ONNX export |
| MediaPipe | .tflite / LiteRT | Gemma family only (pre-converted by Google) |

---

## Sources

- [ExecuTorch Documentation](https://pytorch.org/executorch/stable/)
- [ExecuTorch + KleidiAI on PyTorch blog](https://pytorch.org/blog/unleashing-ai-mobile/)
- [MLC-LLM Documentation](https://llm.mlc.ai/)
- [WebLLM (MLC-AI)](https://webllm.mlc.ai/)
- [Cactus v1 Benchmarks (InfoQ)](https://www.infoq.com/news/2025/12/cactus-on-device-inference/)
- [Gemma 3n on-device guide](https://developers.googleblog.com/en/introducing-gemma-3n-developer-guide/)
- [llama.cpp GitHub](https://github.com/ggerganov/llama.cpp)
- [Qualcomm AI Hub](https://aihub.qualcomm.com/)
