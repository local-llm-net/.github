<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/local-llm-net/.github/main/profile/assets/wordmark-dark.png?v=2">
    <img src="https://raw.githubusercontent.com/local-llm-net/.github/main/profile/assets/wordmark-light.png?v=2" alt="local-llm.net" width="480">
  </picture>
</p>

<p align="center"><b>Private AI that fits your workload, not just your hardware.</b><br>
We build open-source runtimes for running LLMs locally — on servers, desktops, mobile and bare metal — and publish independent guides at <a href="https://local-llm.net">local-llm.net</a>.</p>

<p align="center">
  <a href="https://local-llm.net">local-llm.net</a> ·
  <a href="https://localllm.substack.com">Local AI Dispatch (newsletter)</a> ·
  <a href="mailto:contact@local-llm.net">contact@local-llm.net</a>
</p>

---

Every project here runs inference in-process, on your own hardware: no cloud calls, no per-token fees, no data leaving your boundary. Most projects solve one layer of the stack. We cover it end to end — from a unikernel that boots straight into inference, to a Flutter plugin that runs models in your pocket.

### The stack

| tool | what it does | site & docs |
|---|---|---|
| **[mullama](https://github.com/local-llm-net/mullama)** | Local LLM server + library with **native bindings** for Python, Node.js, Go, PHP, Rust and C/C++. Ollama-style CLI and Modelfiles; embed in-process or serve OpenAI- and Anthropic-compatible APIs with a built-in web UI. | [mullama](https://mullama.local-llm.net) |
| **[unillm](https://github.com/local-llm-net/unillm)** | Inference runtime (Rust). **Modular by design**: many architectures behind one `Model` trait (LLaMA validated end to end), hybrid KV cache, continuous batching, GGUF + SafeTensors weights, CLI and HTTP server. | [unillm](https://unillm.local-llm.net) |
| **[llmdot](https://github.com/local-llm-net/llmdot)** | .NET inference (C#). Run local GGUF models from .NET in-process, with a CLI and `Microsoft.Extensions.AI` integration. Pre-alpha. | [llmdot](https://llmdot.local-llm.net) |
| **[llamafu](https://github.com/local-llm-net/llamafu)** | Mobile inference (Flutter). LLMs **directly on iOS and Android** via FFI: vision, tool calling, streaming, LoRA hot-swapping. Works offline. | [llamafu](https://llamafu.local-llm.net) |
| **[cllm](https://github.com/local-llm-net/cllm)** | Bare-metal unikernel (C). **No operating system.** Boots on x86 hardware and serves inference over HTTP. The kernel *is* the application. | [cllm](https://cllm.local-llm.net) |
| **[clowd](https://github.com/local-llm-net/clowd)** | Desktop assistant (Tauri + Rust). CPU-first **local AI assistant for laptops** — streaming chat, document RAG, built-in OpenAI-compatible API server for editors, MCP tool calling, Whisper voice input. No accounts, no cloud, no telemetry. | [clowd](https://clowd.local-llm.net) |
| **[rullur](https://github.com/local-llm-net/rullur)** | Inference engine (Rust). **Transparent internals**: every step is an inspectable micro-op in a computation graph. Verified on CUDA for LLaMA, Phi-3 and Qwen2.5; more architectures and backends in progress. | [rullur](https://rullur.local-llm.net) |
| **[smid](https://github.com/local-llm-net/smid)** | Research libraries (Rust). Compiles a *known* LLM deployment into an immutable **.smid bundle** under an exact-quality contract — and publishes the measurement discipline, including negative results. | [smid](https://smid.local-llm.net) |
| **[zigllm](https://github.com/local-llm-net/zigllm)** | Educational LLM (Zig). **Learn by building.** 15 architectures, 340+ tests, 6 progressive layers from raw tensors to text generation. | [zigllm](https://zigllm.local-llm.net) |

### What sets the stack apart

- **Every layer, one family** — a server, Rust runtimes, a .NET library, a Flutter plugin, a desktop app, a unikernel and a teaching codebase, all built around local inference.
- **In-process by default** — call the model directly from Python, Node.js, Go, PHP, Rust, C#, Dart or C: no daemon, no HTTP round-trip, no JSON parsing.
- **OpenAI- and Anthropic-compatible APIs** — when you do want a server, mullama speaks both, and imports Ollama Modelfiles.
- **GGUF everywhere** — the same quantized model files work across the stack, from a laptop CPU to a GPU box to a phone.
- **Honest status** — each README says what is verified, what is experimental, and what is still on the roadmap.

### Independent guidance

[local-llm.net](https://local-llm.net) is the vendor-neutral companion to these repos: a directory of 50+ local-AI tools (including ones we don't build), hands-on guides, hardware sizing and cost calculators, and fit assessments for teams deciding between hosted and local inference. Sometimes the right answer is to stay hosted — we publish the evidence either way.

### Get started

```bash
# Local LLM server + library (Linux / macOS)
curl -fsSL https://raw.githubusercontent.com/local-llm-net/mullama/main/scripts/install.sh | sh
mullama run llama3.2:1b "Explain gravity"

# Mobile (Flutter)
flutter pub add llamafu

# .NET command-line tool
dotnet tool install -g Llmdot.Cli

# Rust runtime
cargo add unillm-runtime

# Learn how an LLM works, layer by layer
git clone https://github.com/local-llm-net/zigllm && cd zigllm && zig build test-foundation

# Boot a unikernel in QEMU
git clone --recursive https://github.com/local-llm-net/cllm && cd cllm && make run
```

## Contributors

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/iannini25"><img src="https://github.com/iannini25.png?size=96" width="48" height="48" alt="iannini25" title="iannini25"></a>
<a href="https://github.com/Aadithya-kl"><img src="https://github.com/Aadithya-kl.png?size=96" width="48" height="48" alt="Aadithya-kl" title="Aadithya-kl"></a>
<a href="https://github.com/acarioni"><img src="https://github.com/acarioni.png?size=96" width="48" height="48" alt="acarioni" title="acarioni"></a>
<a href="https://github.com/theofficejackpot"><img src="https://github.com/theofficejackpot.png?size=96" width="48" height="48" alt="theofficejackpot" title="theofficejackpot"></a>
<a href="https://github.com/l1ahim"><img src="https://github.com/l1ahim.png?size=96" width="48" height="48" alt="l1ahim" title="l1ahim"></a>
<a href="https://github.com/yzc3582"><img src="https://github.com/yzc3582.png?size=96" width="48" height="48" alt="yzc3582" title="yzc3582"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/orgs/local-llm-net/projects/1) or say hello in [Discussions](https://github.com/orgs/local-llm-net/discussions).

<!-- contributors:end -->

<sub>local-llm.net is operated by Neul Labs Limited. Tool pages on the site disclose anything we build ourselves — see the [editorial policy](https://www.local-llm.net/editorial-policy/).</sub>
