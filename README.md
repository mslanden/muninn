<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo/raven-white.svg">
    <img src="assets/logo/raven-black.svg" alt="Muninn raven logo" width="120">
  </picture>
</p>

<h1 align="center">Muninn</h1>

Muninn is a macOS-first personal AI assistant built with Tauri 2 + Rust. It runs as a single tray-resident process — no daemon, no separate backend — with a vanilla-JS tile dashboard as the frontend. Two small Swift helpers (Apple Maps and on-device transcription) are bundled alongside the app.

<p align="center">
  <img src="assets/screenshots/chat-maps.png" alt="A Muninn chat finding coffee shops near the Ferry Building, with an Apple Maps card and the answer" width="900">
</p>

## Features

- **Tile dashboard** — chat, tasks, skills, library (memory, skills, content), and activity log tiles in a grid, with pop-out windows and persisted layouts, plus a quick-ask overlay on a global shortcut
- **Agent chat** — 14 model providers over OpenAI- and Anthropic-compatible APIs (OpenAI, Anthropic, Google Gemini, OpenRouter, Groq, DeepSeek, Mistral, MiniMax, Meta, any custom OpenAI-compatible endpoint, and more) with a shared in-Rust tool loop, streaming, stop, image input, chat history with pin/rename/search/export, and automatic context summarizing for long chats
- **Tools** — workspace-scoped files, search and shell (with background processes), git/code/test tools, web search and fetch, image generation, Apple Maps places and directions (no API key), screen capture and app launching, headless page capture, PDF creation from HTML, Apple Mail (drafts only) and Calendar. Only a core set is sent to the model up front; the rest load on demand by group
- **Subagents** — the model can hand self-contained work to isolated subagents, several running at once
- **Skills** — reusable instructions in the standard Agent Skills layout (`SKILL.md` + reference files), run with `/name` in chat or pinned to a task
- **Memory** — markdown notes the model reads and writes itself, with your profile and an index added to every prompt
- **Connections** — one window for provider keys, model switching, turning tool groups and single tools on or off, and adding MCP servers
- **Scheduled tasks** — natural-language schedules (`every 30s`, `daily at 09:00`, `every monday at 10:00`, `every weekday at 08:00`), task chaining with condition gates, per-run history, and per-task workspace and skill targeting
- **Voice input** — on-device transcription by a Swift sidecar (Apple SpeechAnalyzer on macOS 26, SFSpeechRecognizer before that), with cloud Whisper (Groq/OpenAI) as fallback
- **Safety boundaries** — workspace-scoped file access, dangerous-command detection with in-chat approval, optional LLM verification of commands, approval before the agent creates skills or changes safety settings, and secret redaction for anything crossing into the webview

## Screenshots

| Scheduled tasks | Connections |
| --- | --- |
| <img src="assets/screenshots/tasks.png" alt="Tasks view with three scheduled tasks" width="440"> | <img src="assets/screenshots/connections.png" alt="Connections window with the model provider, Mac apps, services and MCP servers" width="440"> |

Screenshots were taken with a fresh profile and a free OpenRouter model.

## Prerequisites

- Rust toolchain (`rustup`, `cargo`)
- Node.js + npm
- Xcode Command Line Tools (`xcode-select --install`) — `swiftc` builds the transcriber and Apple Maps sidecars
- An API key for at least one model provider. Add it in the app's Connections window, or set an env var:
  - `OPENAI_API_KEY` for the OpenAI provider
  - `MINIMAX_API_KEY` (or `ANTHROPIC_API_KEY`) for the MiniMax Anthropic-compatible provider; optional `MINIMAX_ANTHROPIC_BASE_URL` (default `https://api.minimax.io/anthropic`)
  - Optional: a Groq key for faster cloud transcription

Keys saved in the app take precedence over env vars.

## Run (dev)

```bash
npm install
npm run tauri dev
```

`npm run dev` alone runs the Vite frontend without the Rust host (useful for pure UI work; `invoke` calls will error).

## Build

```bash
npm run build
npm run tauri build          # production .app bundle
```

For a debug bundle with working voice features (mic + speech-recognition entitlements):

```bash
npm run tauri build -- --debug
npm run sign-dev
npm run start
```

## Checks & tests

```bash
cargo check --manifest-path src-tauri/Cargo.toml   # Rust type-check
cargo test --manifest-path src-tauri/Cargo.toml --lib
npm run lint
npm run format:check
```

CI runs `cargo check`, `cargo test` and `npm run build` on every push and pull request.

## Notes

- The app is tray-resident: closing the window hides it; quit from the tray menu.
- Data lives in SQLite at `~/Library/Application Support/com.marcelinolanden.muninn/muninn.db`; memory notes and skills are folders next to it.
- See [CLAUDE.md](CLAUDE.md) for architecture details and contributor conventions, and [ROADMAP.md](ROADMAP.md) for what has shipped and what was decided against.
