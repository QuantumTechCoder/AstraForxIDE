<div align="center">
  <img src="assets/cover.jpg" alt="AstraForxIDE Banner" width="100%" />

  # AstraForxIDE

  **Ultra-lightweight, visually refined, and deeply configurable native IDE built with Rust, Tauri v2, SolidJS, and CodeMirror 6.**

  [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
  [![Architecture Plan](https://img.shields.io/badge/Roadmap-PLAN1.md-00D8FF.svg)](PLAN1.md)
  [![Contributors Welcome](https://img.shields.io/badge/Contributors-Welcome-8A2BE2.svg)](CONTRIBUTING.md)

</div>

---

## Why AstraForxIDE?

Modern IDEs ship an entire Chromium + Node runtime, routinely consuming **500 MB–1.5 GB of RAM** at idle. **AstraForxIDE** focuses on two core pillars—with modular AI built cleanly as an optional side feature:

1. **Ultra-Lightweight Native Speed**: ~10–15 MB installer, < 80 MB idle RAM, and < 200 ms cold start.
2. **Visual Beauty & Full Configurability**: A pixel-crisp, modern interface with 1:1 polish, customizable themes, layouts, keymaps, typography, and modular panels—tailored to your exact workflow.
3. **Optional AI Side Feature**: Universal BYOK + 1-click hardware-aware local Ollama, with zero overhead when not in use.

| Metric | Target |
| :--- | :--- |
| **Installer Size** | ~10–15 MB (OS WebView, zero bundled Chromium) |
| **Idle Memory** | < 80 MB RAM |
| **Cold Start** | < 200 ms |
| **Customization** | Themes, keybindings, layouts, fonts, and panel presets |
| **AI (Optional)** | Universal BYOK + 1-Click Local Ollama |

---

## Architecture

<p align="center">
  <img src="assets/architecture.jpg" alt="AstraForxIDE Architecture" width="90%" />
</p>

- **Frontend (`SolidJS` + `CodeMirror 6` + `xterm.js`)**: Direct DOM updates with no Virtual DOM overhead, multi-cursor editing, inline AI diffs (`Ctrl+K`), and ghost-text completions.
- **Rust Core (`astra-core`)**:
  - `astra-fs`: Async file watcher (`notify`) and ripgrep-speed search (`grep-searcher` + `ignore`).
  - `astra-pty`: Native ConPTY / Unix PTY streaming via `portable-pty`.
  - `astra-lsp`: Lazy, on-demand Language Server Protocol multiplexer.
- **Hardware-Aware AI (`astra-specs` + `astra-ai`)**:
  - Probes CPU SIMD flags, RAM, and **all GPUs** (including direct `nvidia-smi` and DXGI/WMI queries so sleeping laptop dGPUs behind MUX switches are detected).
  - **1-Click Local Ollama**: Automatically selects and pulls the right quantized coding model for your exact VRAM/RAM profile.
  - **Permission-Gated Driver Updates**: Checks NVIDIA driver currency when both an NVIDIA GPU and local Ollama are present, and asks explicit permission before updating.
  - **Universal BYOK**: OpenAI, Anthropic, Google Gemini, DeepSeek, Groq, OpenRouter, or any custom OpenAI-compatible endpoint (keys stored in the OS keychain).

See **[PLAN1.md](PLAN1.md)** for the full Phase 1 architecture and milestone roadmap.

---

## Contributing

We are actively looking for collaborators in **Rust**, **SolidJS / CodeMirror 6**, **LSP integration**, and **local LLM tooling**. Read [CONTRIBUTING.md](CONTRIBUTING.md) or check out open issues to get started.

## License

Released under the [MIT License](LICENSE).
