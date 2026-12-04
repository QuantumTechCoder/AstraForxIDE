# Contributing to AstraForxIDE

Thanks for your interest in building **AstraForxIDE**! Every contribution—from Rust core modules and CodeMirror 6 extensions to bug reports and benchmarks—is welcome.

## Where We Need Help Most
1. **Rust Core (`astra-core`)**: Tauri v2 IPC commands, `portable-pty` terminal streaming, `notify` + `grep-searcher` file indexing, and on-demand LSP multiplexing.
2. **Hardware & Local AI (`astra-specs` / `astra-ai`)**: Cross-platform GPU probing (`nvidia-smi`, DXGI/WMI, `rocm-smi`), Ollama model sizing, and streaming BYOK provider adapters.
3. **Frontend (`SolidJS` + `CodeMirror 6`)**: Virtualized file explorer, multi-pane tab groups, inline AI diff overlays (`Ctrl+K`), and ghost-text completions.

## Development Workflow

1. **Fork & Clone** the repository:
   ```bash
   git clone https://github.com/<your-username>/AstraForxIDE.git
   cd AstraForxIDE
   ```
2. **Create a Feature Branch**:
   ```bash
   git checkout -b feat/short-description
   ```
3. **Keep Performance First**:
   - Avoid heavy runtime dependencies that bloat binary size or idle RAM.
   - Keep Rust and frontend code modular, well-typed, and free of unnecessary allocations on hot paths.
4. **Commit Style**:
   Use Conventional Commits where possible:
   - `feat: ...`
   - `fix: ...`
   - `perf: ...`
   - `docs: ...`
   - `refactor: ...`
5. **Open a Pull Request**:
   Fill out the PR template with a clear summary, linked issue, and test/benchmark results.

## Code of Conduct
Please follow our [Code of Conduct](CODE_OF_CONDUCT.md) in all interactions.
