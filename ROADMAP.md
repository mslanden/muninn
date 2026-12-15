# Muninn Roadmap

Last updated: 2026-12-14. The original V1 parity plan (recreating the Verus app workflows in Tauri + Rust with no daemon) shipped in full and this file no longer tracks it — see git history for the old document.

## Shipped

Everything below is live on `main`:

- **Core app** — tile dashboard (chat, tasks, skills, library, memory, content, activity), pop-out windows, persisted layouts, quick-ask overlay, tray-resident lifecycle
- **Chat & providers** — streaming, stop, slash commands, session history with pin/rename/delete/search/export, provider/model selector with fetch-models + test-connection (OpenAI, MiniMax/Anthropic-compatible, Meta, custom endpoints), native vision (paste/drag/attach images), cross-turn context summarizing
- **Agent tooling** — workspace-scoped file/search/shell with background processes, write/edit/append, git/code/http/test, web search/fetch, image gen, Apple Maps (MapKit sidecar, replaced Mapbox 2026-11-18), screen capture/open app, headless page capture, `create_pdf`, Apple Mail (draft-only) and Calendar, settings self-config (schema allowlist + ask_user gating), MCP servers
- **Tool diet** — 2026-11-18: only core tool schemas go out with each request; the other groups (code, screen, media, mail, calendar, maps, tasks, settings) load on demand via `load_tools` (`toolsets.rs`)
- **Skills** — 2026-10-28: replaced custom agents; Agent Skills layout, `/name` in chat, pinned to tasks, gated create/update/delete
- **Subagents** — the `subagent` tool runs isolated, non-nesting sub-sessions, several in parallel; replaced `call_agent` delegation
- **Connections window** — provider keys, model switching, tool-group and per-tool switches, MCP add/remove (replaced the Tools tile and Settings' key/MCP pages)
- **Tasks** — natural-language schedules, chaining with condition gates, per-run history, run-now/pause/fail states, once-mode, per-task workspace + skill targeting, concurrent scheduler
- **Safety** — workspace scoping, dangerous-command detection with approval prompts, LLM auto-verify with deferred-command queue, secret redaction, `/goal` auto-continue loop
- **Memory** — 2026-10-28: model-managed markdown notes (`memory` tool) with a pinned about-me note and a prompt index; the old entity/episode/embedding tables were dropped 2026-11-18
- **Transcription** — voice input via on-device Swift sidecar (SpeechAnalyzer on macOS 26, SFSpeechRecognizer fallback), cloud whisper (Groq/OpenAI) fallback

## Next up (candidates)

Platform:

- [ ] Frontend test suite (none exists today; `npm run lint` / `prettier` are in place but not run in CI)
- [ ] Bring `src/` in line with Prettier and add lint + format checks to CI

## Non-goals (decided)

- **Video editing / Media Studio** — shipped 2026-06/07, removed 2026-11-17 (video editor, then the whole Studio tile). Replaced by the `create_pdf` tool; everything else is done in chat.
- **Mobile companion** — shipped 2026-07, removed 2026-11-18 (axum HTTP/WS server, QR pairing, embedded phone UI).
- **AI news feeds** — removed 2026-11-18: 2,823 generated items, 25 ever opened, and no refresh for two months without anyone noticing. A scheduled task (optionally producing a PDF digest) covers the need.
- **Web tile** — removed 2026-11-18: a separate AI search box that duplicated chat's web_search/web_fetch and was pinned to MiniMax regardless of the configured model.
- **Custom agents** — replaced by skills + subagents 2026-10-28; the `agents` table was dropped 2026-11-18.
- **Daemon/sidecar backend** — all state and logic stay in the single Tauri Rust process (the Swift helpers are stateless one-shot CLIs).

## Housekeeping

- Update this file when an item ships or a new decision lands; keep "Shipped" as a one-line-per-feature summary, not a changelog.
