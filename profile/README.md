<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/local-llm-net/.github/main/profile/assets/wordmark-dark.png?v=2">
    <img src="https://raw.githubusercontent.com/local-llm-net/.github/main/profile/assets/wordmark-light.png?v=2" alt="local-llm.net" width="480">
  </picture>
</p>

<p align="center"><b>Run AI on your own devices. Build apps that do the same.</b><br>
Open-source tools for chatting with local models, working with documents and adding AI to your software.</p>

<p align="center">
  <a href="https://github.com/local-llm-net/clowd/releases/latest">Download Clowd</a> ·
  <a href="https://github.com/local-llm-net/mullama#readme">Build with Mullama</a> ·
  <a href="https://www.local-llm.net/">Local AI guides</a>
</p>

## Use local AI

**[Clowd](https://github.com/local-llm-net/clowd)** is a desktop assistant for Windows, macOS and Linux. Choose a model that fits your computer’s memory, start a chat or ask questions about your documents and follow citations back to the source. Clowd runs on a CPU, so you can start with a laptop.

[Installation guide](https://github.com/local-llm-net/clowd/blob/main/documentation/docs/getting-started/install.md) · [Your first chat](https://github.com/local-llm-net/clowd/blob/main/documentation/docs/getting-started/first-chat.md)

**[DSCode](https://github.com/local-llm-net/dscode)** is a code editor that connects to the model running in Clowd. Ask it to explain a function, plan a change or suggest edits across files you choose. Review each change in the editor before applying it.

**[Clowd Mobile](https://github.com/local-llm-net/clowd-mobile)** is the beta companion for Android and iOS. Pair it with Clowd or Mullama over your local network or Tailscale. Your computer runs the model and streams replies to your phone.

**[Ukkin](https://github.com/local-llm-net/ukkin)** is an experimental Flutter app for creating personal AI agents that automate everyday tasks. It uses [Llamafu](https://github.com/local-llm-net/llamafu) to run language models directly on your phone.

**[HeyMate](https://github.com/local-llm-net/heymate)** is a desktop companion for hands-on tasks. On Windows, dictate a note, follow changes in a window or review a sequence of actions before it runs. Speech recognition and chat run locally with Whisper and Mullama. The experimental macOS and Linux clients support typed chat and spoken replies.

[Windows preview](https://github.com/local-llm-net/heymate/releases) · [Desktop commands](https://github.com/local-llm-net/heymate/blob/main/docs/guide.md#windows-desktop-controls) · [Help test HeyMate](https://github.com/local-llm-net/heymate/issues?q=is%3Aopen+label%3Atesting)

**Choosing a model or a computer?** [local-llm.net](https://www.local-llm.net/) publishes independent guides, hardware sizing tools and cost calculators. The [compatibility matrix](https://github.com/local-llm-net/.github/tree/main/compat) shows results from real hardware, including failed runs.

## Build with local AI

Start with **[Mullama](https://github.com/local-llm-net/mullama)** to run a model from the command line, serve OpenAI- and Anthropic-compatible APIs or embed inference in your application. It provides bindings for Python, Node.js, Go, PHP, Rust and C/C++.

After [installing Mullama](https://github.com/local-llm-net/mullama#install), try a small model:

```sh
mullama run llama3.2:1b "Explain how a heat pump works in two sentences."
```

| Goal | Start here |
| --- | --- |
| Run a model directly on an Android or iOS device | [Llamafu](https://github.com/local-llm-net/llamafu), a Flutter plugin for llama.cpp |
| Load GGUF models in a .NET application | [llmdot](https://github.com/local-llm-net/llmdot), a C# runtime and CLI (pre-alpha) |
| Work on inference engines in Rust | [unillm](https://github.com/local-llm-net/unillm), a modular runtime with a shared `Model` trait |
| Learn how an LLM generates text | [zigllm](https://github.com/local-llm-net/zigllm/tree/main/course), a six-lesson course with exercises in Zig |

Compare [local AI servers and desktop apps](https://github.com/local-llm-net/awesome-local-llm-servers), [llama.cpp bindings by language](https://github.com/local-llm-net/awesome-llama-cpp-bindings) and [Rust inference libraries](https://github.com/local-llm-net/awesome-rust-llm-inference).

## Contribute

Try a [good first issue](https://github.com/search?q=org%3Alocal-llm-net+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues), browse [scoped tasks with acceptance criteria](https://github.com/search?q=org%3Alocal-llm-net+is%3Aissue+is%3Aopen+label%3Aagent-ready&type=issues) or explore the [roadmap](https://github.com/orgs/local-llm-net/projects/1). Comment on an issue to claim it and follow the [contributing guide](https://github.com/local-llm-net/.github/blob/main/CONTRIBUTING.md).

You can also [share a model test](https://github.com/local-llm-net/.github/blob/main/compat/CONTRIBUTING.md), [report how the mobile app worked on your phone](https://github.com/local-llm-net/clowd-mobile/issues/new?template=test_report.yml) or ask a question in [Discussions](https://github.com/orgs/local-llm-net/discussions).

[Mentorship programme](https://github.com/orgs/local-llm-net/discussions/2) · [Contributor directory](https://github.com/local-llm-net/talent) · [Local AI Dispatch](https://localllm.substack.com) · [Contact](mailto:contact@local-llm.net)

## Contributors

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/pcaarvalho"><img src="https://github.com/pcaarvalho.png?size=96" width="48" height="48" alt="pcaarvalho" title="pcaarvalho"></a>
<a href="https://github.com/sapeyasapeya-create"><img src="https://github.com/sapeyasapeya-create.png?size=96" width="48" height="48" alt="sapeyasapeya-create" title="sapeyasapeya-create"></a>
<a href="https://github.com/iannini25"><img src="https://github.com/iannini25.png?size=96" width="48" height="48" alt="iannini25" title="iannini25"></a>
<a href="https://github.com/suirindo"><img src="https://github.com/suirindo.png?size=96" width="48" height="48" alt="suirindo" title="suirindo"></a>
<a href="https://github.com/WTFitsmemyself"><img src="https://github.com/WTFitsmemyself.png?size=96" width="48" height="48" alt="WTFitsmemyself" title="WTFitsmemyself"></a>
<a href="https://github.com/Aadithya-kl"><img src="https://github.com/Aadithya-kl.png?size=96" width="48" height="48" alt="Aadithya-kl" title="Aadithya-kl"></a>
<a href="https://github.com/westurner"><img src="https://github.com/westurner.png?size=96" width="48" height="48" alt="westurner" title="westurner"></a>
<a href="https://github.com/jay23606"><img src="https://github.com/jay23606.png?size=96" width="48" height="48" alt="jay23606" title="jay23606"></a>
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
