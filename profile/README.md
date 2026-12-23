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

Every project here runs inference in-process, on your own hardware: no cloud calls, no per-token fees, no data leaving your boundary. Most projects solve one layer of the stack. We cover it end to end — from a unikernel that boots straight into an HTTP server, to a Flutter plugin that runs models in your pocket.

### The stack

| tool | what it does | start contributing |
|---|---|---|
| **[mullama](https://github.com/local-llm-net/mullama)** | Local LLM server + library with **native bindings** for Python, Node.js, Go, PHP, Rust and C/C++. Ollama-style CLI and Modelfiles; embed in-process or serve OpenAI- and Anthropic-compatible APIs with a built-in web UI. | [good first issues](https://github.com/local-llm-net/mullama/issues?q=is%3Aopen+label%3A%22good+first+issue%22) |
| **[unillm](https://github.com/local-llm-net/unillm)** | Inference runtime (Rust). **Modular by design**: many architectures behind one `Model` trait (LLaMA validated end to end), hybrid KV cache, continuous batching, GGUF + SafeTensors weights, CLI and HTTP server. | [good first issues](https://github.com/local-llm-net/unillm/issues?q=is%3Aopen+label%3A%22good+first+issue%22) |
| **[llmdot](https://github.com/local-llm-net/llmdot)** | .NET inference (C#). Run local GGUF models from .NET in-process, with a CLI and `Microsoft.Extensions.AI` integration. Pre-alpha. | [good first issues](https://github.com/local-llm-net/llmdot/issues?q=is%3Aopen+label%3A%22good+first+issue%22) |
| **[llamafu](https://github.com/local-llm-net/llamafu)** | Mobile inference (Flutter). LLMs **directly on iOS and Android** via FFI: vision, tool calling, streaming, LoRA hot-swapping. Works offline. | [good first issues](https://github.com/local-llm-net/llamafu/issues?q=is%3Aopen+label%3A%22good+first+issue%22) |
| **[cllm](https://github.com/local-llm-net/cllm)** | Bare-metal unikernel (C). **No operating system.** Boots on x86 and serves HTTP with no OS; linking LLM inference into the kernel is the open challenge. The kernel *is* the application. | [good first issues](https://github.com/local-llm-net/cllm/issues?q=is%3Aopen+label%3A%22good+first+issue%22) |
| **[clowd](https://github.com/local-llm-net/clowd)** | Desktop assistant (Tauri + Rust). CPU-first **local AI assistant for laptops** — streaming chat, document RAG, built-in OpenAI-compatible API server for editors, MCP tool calling, Whisper voice input. No accounts, no cloud, no telemetry. | [good first issues](https://github.com/local-llm-net/clowd/issues?q=is%3Aopen+label%3A%22good+first+issue%22) |
| **[rullur](https://github.com/local-llm-net/rullur)** | Inference engine (Rust). **Transparent internals**: every step is an inspectable micro-op in a computation graph. Verified on CUDA for LLaMA, Phi-3 and Qwen2.5; more architectures and backends in progress. | [good first issues](https://github.com/local-llm-net/rullur/issues?q=is%3Aopen+label%3A%22good+first+issue%22) |
| **[smid](https://github.com/local-llm-net/smid)** | Research libraries (Rust). Compiles a *known* LLM deployment into an immutable **.smid bundle** under an exact-quality contract — and publishes the measurement discipline, including negative results. | [good first issues](https://github.com/local-llm-net/smid/issues?q=is%3Aopen+label%3A%22good+first+issue%22) |
| **[zigllm](https://github.com/local-llm-net/zigllm)** | Educational LLM (Zig). **Learn by building.** 15 architectures, 340+ tests, 6 progressive layers from raw tensors to text generation. | [good first issues](https://github.com/local-llm-net/zigllm/issues?q=is%3Aopen+label%3A%22good+first+issue%22) |

### Which project should I use?

- **Run a local model today, from your own code or as a server:** [mullama](https://github.com/local-llm-net/mullama) (llama.cpp-backed; Python, Node.js, Go, PHP, Rust, C).
- **A desktop app for chat and your documents:** [clowd](https://github.com/local-llm-net/clowd).
- **On a phone:** [llamafu](https://github.com/local-llm-net/llamafu) (Flutter). **From .NET:** [llmdot](https://github.com/local-llm-net/llmdot).
- **Many model architectures in pure Rust:** [unillm](https://github.com/local-llm-net/unillm). **Understand GPU serving step by step:** [rullur](https://github.com/local-llm-net/rullur). **Measure deployments honestly:** [smid](https://github.com/local-llm-net/smid).
- **Learn how an LLM works by building one:** [zigllm](https://github.com/local-llm-net/zigllm). **Run without an OS:** [cllm](https://github.com/local-llm-net/cllm).

### Contribute

Local AI is going mainstream, and these projects are early enough that one contributor can shape them. Read [the vision and tickets you can take on today](https://github.com/orgs/local-llm-net/discussions/9), browse the [roadmap board](https://github.com/orgs/local-llm-net/projects/1), or say hello in [Discussions](https://github.com/orgs/local-llm-net/discussions). Ran a project on your own hardware? A test report counts as a contribution. Mentorship is available through the [Open Source Mentorship Programme](https://github.com/orgs/local-llm-net/discussions/2).

### Pick a track

New here? Pick the kind of work you enjoy. Each link is a search of open `good first issue` issues:

- **No code: docs, examples and listings.** [Docs and listing issues](https://github.com/search?q=org%3Alocal-llm-net+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+label%3Adocumentation%2Cdocs%2Clisting&type=issues) across every project, including the awesome lists.
- **Tests and reliability.** [Testing issues](https://github.com/search?q=org%3Alocal-llm-net+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+label%3Atesting&type=issues) across the stack.
- **Rust runtimes and apps.** [unillm, rullur, smid and clowd](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+-label%3Alisting+repo%3Alocal-llm-net%2Funillm+repo%3Alocal-llm-net%2Frullur+repo%3Alocal-llm-net%2Fsmid+repo%3Alocal-llm-net%2Fclowd&type=issues).
- **Bindings and mobile.** [mullama (Python, Node.js, Go, PHP, Rust, C), llamafu (Flutter) and llmdot (.NET)](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+-label%3Alisting+repo%3Alocal-llm-net%2Fmullama+repo%3Alocal-llm-net%2Fllamafu+repo%3Alocal-llm-net%2Fllmdot&type=issues).
- **Close to the metal.** [cllm (C unikernel) and zigllm (Zig)](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+-label%3Alisting+repo%3Alocal-llm-net%2Fcllm+repo%3Alocal-llm-net%2Fzigllm&type=issues).

Comment on an issue to claim it. The [contributing guide](https://github.com/local-llm-net/.github/blob/main/CONTRIBUTING.md) covers the rest.

### Finished one? Try a second project

A second project is the quickest way to learn how the pieces fit:

- **mullama and clowd:** clowd's inference engine is built on mullama, and both are adding Ollama-compatible API endpoints so tools like Open WebUI can connect ([mullama#59](https://github.com/local-llm-net/mullama/issues/59), [clowd#33](https://github.com/local-llm-net/clowd/issues/33)).
- **GGUF across the stack:** mullama, llamafu, llmdot and unillm all load GGUF model files. A model that misbehaves in one is worth testing in another.
- **[`integration` issues](https://github.com/search?q=org%3Alocal-llm-net+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues)** connect a project to the tools people already use.

Merged work is credited on the wall below, and you can list yourself in **[local-llm-net talent](https://github.com/local-llm-net/talent)** with your merged pull requests as proof of work. Tips: [Standing out as a local-llm-net contributor](https://github.com/local-llm-net/.github/blob/main/STANDING-OUT.md).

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
<a href="https://github.com/suirindo"><img src="https://github.com/suirindo.png?size=96" width="48" height="48" alt="suirindo" title="suirindo"></a>
<a href="https://github.com/pcaarvalho"><img src="https://github.com/pcaarvalho.png?size=96" width="48" height="48" alt="pcaarvalho" title="pcaarvalho"></a>
<a href="https://github.com/sapeyasapeya-create"><img src="https://github.com/sapeyasapeya-create.png?size=96" width="48" height="48" alt="sapeyasapeya-create" title="sapeyasapeya-create"></a>
<a href="https://github.com/Aadithya-kl"><img src="https://github.com/Aadithya-kl.png?size=96" width="48" height="48" alt="Aadithya-kl" title="Aadithya-kl"></a>
<a href="https://github.com/Sarbansah07"><img src="https://github.com/Sarbansah07.png?size=96" width="48" height="48" alt="Sarbansah07" title="Sarbansah07"></a>
<a href="https://github.com/Boulea7"><img src="https://github.com/Boulea7.png?size=96" width="48" height="48" alt="Boulea7" title="Boulea7"></a>
<a href="https://github.com/HendricSimarmata"><img src="https://github.com/HendricSimarmata.png?size=96" width="48" height="48" alt="HendricSimarmata" title="HendricSimarmata"></a>
<a href="https://github.com/vidde7"><img src="https://github.com/vidde7.png?size=96" width="48" height="48" alt="vidde7" title="vidde7"></a>
<a href="https://github.com/neelmali182"><img src="https://github.com/neelmali182.png?size=96" width="48" height="48" alt="neelmali182" title="neelmali182"></a>
<a href="https://github.com/sapeya-dev"><img src="https://github.com/sapeya-dev.png?size=96" width="48" height="48" alt="sapeya-dev" title="sapeya-dev"></a>
<a href="https://github.com/acarioni"><img src="https://github.com/acarioni.png?size=96" width="48" height="48" alt="acarioni" title="acarioni"></a>
<a href="https://github.com/theofficejackpot"><img src="https://github.com/theofficejackpot.png?size=96" width="48" height="48" alt="theofficejackpot" title="theofficejackpot"></a>
<a href="https://github.com/l1ahim"><img src="https://github.com/l1ahim.png?size=96" width="48" height="48" alt="l1ahim" title="l1ahim"></a>
<a href="https://github.com/yzc3582"><img src="https://github.com/yzc3582.png?size=96" width="48" height="48" alt="yzc3582" title="yzc3582"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/orgs/local-llm-net/projects/1) or say hello in [Discussions](https://github.com/orgs/local-llm-net/discussions).

<!-- contributors:end -->

<sub>local-llm.net is operated by Neul Labs Limited. Tool pages on the site disclose anything we build ourselves — see the [editorial policy](https://www.local-llm.net/editorial-policy/).</sub>
