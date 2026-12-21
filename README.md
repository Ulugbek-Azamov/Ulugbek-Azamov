### Ulugbek Azamov

Systems and AI engineer building low-latency native desktop agents, multi-lane orchestration engines, and local-first software in Rust, Python, and TypeScript.

---

### Selected Systems

| Project | Stack | Summary | Status |
|---|---|---|---|
| **AeroDive** | `Rust 2024` · `Win32 / COM / WinRT` | Native 15 MiB Windows 11 desktop AI agent with a 4-lane parallel DAG orchestrator (`Windows.Graphics.Capture`, cached COM `IUIAutomation`, multiplexed Chrome CDP, concurrent ACP agents). Measured `0.14 ms` zero-copy frame probe, `0.15 ms` global killswitch, and `0 px` cursor drift in background mode. | Private · v0.1.0 ready |
| **DegenView / PyPine** | `Rust` · `Python` | Quantitative charting and strategy platform with a native Pine AI/News/ML bridge and reinforcement-learning reward shaping. | Private |
| **HarmonyCut AI** | `Python` | Broadcast-style AI video editing and NLE workstation. | Private |
| **Inpenso 2027** | `HTML` · `Local-First` | Local-first personal finance ledger and daily operating system. | Private |
| **AzamovLanguages** | `TypeScript` | Interactive language-learning web application. | Private |

---

### Core Stack

- **Systems & Native:** Rust (2024), `tokio`, Win32 / COM / WinRT (`WGC`, `IUIAutomation`, `WIC`), `tiny-skia`, SID-locked Named Pipe IPC
- **AI & Orchestration:** Parallel DAG task scheduling, Chrome DevTools Protocol (CDP), MCP / ACP, Gemini Live, OpenAI Realtime, local Ollama & ONNX STT
- **Security & Web:** TypeScript, Python 3.12, Win32 ACL binary verification, prompt-injection fencing, secret redaction, local-first storage

---

### Engineering Principles

- **Native performance over wrapper bloat:** Single compiled binaries, zero-copy GPU probes, and direct OS APIs instead of heavy browser shells.
- **Deterministic boundaries around stochastic models:** Non-waivable local risk floors, physical-input provenance, and password-subtree isolation.
- **Local-first by default:** Private state, encrypted credentials, and offline-capable execution before cloud dependencies.

---

<p align="left">
  <a href="https://github.com/Ulugbek-Azamov"><b>GitHub</b></a> ·
  <a href="mailto:azamov.f2008@gmail.com"><b>Email</b></a>
</p>
