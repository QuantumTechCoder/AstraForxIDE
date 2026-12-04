# AstraForxIDE — Architecture & Roadmap (Plan 1)

**AstraForxIDE** is an ultra-lightweight, native-speed IDE engineered to deliver a visually refined, deeply configurable editing experience—matching modern IDEs (Cursor, Antigravity) 1:1 in polish at a fraction of their memory and disk footprint, with modular AI included as an optional side feature.

---

## Core Design Targets

| Metric / Pillar | Target |
| :--- | :--- |
| **1. Footprint & Speed** | ~10–15 MB installer · < 80 MB idle RAM · < 200 ms cold start |
| **2. Visual UI & Configurability** | Pixel-crisp modern UI, full theme/layout/keymap/CSS token customization |
| **3. Optional AI Side Feature** | Universal BYOK + 1-Click Local Ollama (zero overhead when disabled) |

---

## System Architecture

```
+-------------------------------------------------------------------+
|               Frontend: SolidJS + CodeMirror 6 + xterm.js         |
|  - Activity Bar, Virtualized File Tree, Multi-Pane Tabs           |
|  - Inline AI Diffs (Ctrl+K), Ghost-Text, Agentic Composer Sidebar |
+---------------------------------+---------------------------------+
                                  | Tauri v2 IPC / Streaming Channels
+---------------------------------v---------------------------------+
|                    Rust Core (astra-core / Tauri v2)              |
|  +--------------+  +--------------+  +-------------------------+  |
|  |   astra-fs   |  |  astra-pty   |  |        astra-lsp        |  |
|  | notify + rg  |  | portable-pty |  | On-demand LSP multiplex |  |
|  +--------------+  +--------------+  +-------------------------+  |
|  +------------------------------+  +---------------------------+  |
|  |          astra-specs         |  |         astra-ai          |  |
|  | CPU / RAM / nvidia-smi / DXGI|  | BYOK Router + 1-Click     |  |
|  | + Permission-Gated Driver    |  | Ollama + Auto-Model Pull  |  |
|  |   Update Checks              |  |                           |  |
|  +------------------------------+  +---------------------------+  |
+-------------------------------------------------------------------+
```

### 1. Zero-Bloat Frontend (`SolidJS` + `CodeMirror 6`)
- **SolidJS**: Compiles templates directly to DOM operations with no Virtual DOM diffing overhead.
- **CodeMirror 6**: ~150 KB gzipped editor core supporting multi-cursor editing, Lezer/Tree-sitter syntax highlighting, inline diff overlays, and ghost-text completions.
- **xterm.js**: GPU/Canvas-accelerated terminal front-end backed by native OS pseudo-terminals.

### 2. Native Rust Backend (`astra-core`)
- **`astra-fs`**: Async file watching (`notify`) and instant project-wide search powered by `grep-searcher` + `ignore`.
- **`astra-pty`**: Native ConPTY (Windows) and Unix PTY (`portable-pty`) streamed over Tauri channels.
- **`astra-lsp`**: Lazy Language Server Protocol multiplexer—spawns language servers only for active file types and reclaims idle processes.

### 3. Hardware-Aware AI & 1-Click Ollama (`astra-specs` + `astra-ai`)
- **Deep Hardware & dGPU Detection**: Laptops with hybrid graphics or MUX switches often hide sleeping discrete GPUs from basic OS queries. `astra-specs` probes:
  - CPU topology and SIMD capabilities (`AVX2` / `AVX-512`)
  - Total & available system RAM and disk space
  - Direct `nvidia-smi` invocation alongside DXGI/WMI (Windows) and `lspci`/`rocm-smi` (Linux)
- **1-Click Local Ollama**:
  - Detects or installs Ollama automatically.
  - Selects the optimal quantized coding model for the machine's exact VRAM/RAM profile (e.g., `qwen2.5-coder:1.5b` for CPU/4 GB, `7b` for 8 GB VRAM, `14b`/`32b` for 16–24 GB+ VRAM) and pulls it with live progress.
- **Permission-Gated Driver Updates**:
  - When both an NVIDIA GPU (`nvidia-smi`) and local Ollama are detected, AstraForxIDE checks for driver updates in the background and **asks the user for permission** before downloading or installing—never interrupting active coding.
- **Universal BYOK**:
  - First-class support for OpenAI, Anthropic, Google Gemini, DeepSeek, Groq, OpenRouter, and any custom OpenAI-compatible endpoint. API keys are stored in the OS credential manager (`keyring`), never in plaintext.

---

## Milestones

- [x] **M0 — Architecture & Repo Bootstrap**: Core design, `.git/info/exclude` hygiene, `PLAN1.md`.
- [ ] **M1 — Shell & Core Workspace**: Tauri v2 + SolidJS layout, virtualized file tree, CodeMirror 6 tabs, integrated `portable-pty` terminal.
- [ ] **M2 — Hardware Probe & 1-Click Ollama**: `astra-specs` (`nvidia-smi` + DXGI), Ollama lifecycle + auto-model installer, permission-gated NVIDIA driver check.
- [ ] **M3 — Universal AI & Editor Parity**: Streaming BYOK router, inline `Ctrl+K` diffs, ghost-text autocomplete, `@`-context agent sidebar, on-demand LSP.
- [ ] **M4 — Polish & Benchmarks**: Startup/RAM profiling (< 200 ms cold start, < 80 MB idle), cross-platform installers.

---

## Contributing

AstraForxIDE is open to collaborators across **Rust systems engineering**, **SolidJS / CodeMirror 6 UI**, **LSP integration**, and **local LLM tooling**. Open an issue or PR to claim a milestone item.
