# OxAgent

**A local-first coding-agent platform: your projects, your models, your machine.**

OxAgent runs agent turns against a project workspace — with approval gates, a
sandboxed tool surface, persistent sessions, and a first-class benchmark harness
for comparing models on the same work.

## What's in the platform

- **OxLoop** — the agent runtime: turn execution, context assembly, tool dispatch,
  approval broker, and SQLite turn persistence.
- **Gateway** — an authenticated REST/SSE service over the same runtime, serving
  the desktop client and a phone-or-laptop pairing surface.
- **OxAgent Desktop** — a native Tauri app: project threads, agent chat, files,
  review diffs, terminal, and a canvas panel.
- **OxAgent CLI** — the `oxagent` binary: agent sessions, gateway control, and
  automation.
- **OxMark** — the evaluation harness: reproducible benchmark runs, per-task
  scoring, render checks, and token/cost accounting.

## Local-first, by default

Bring your own model — local runtimes such as LM Studio, Ollama, and llama.cpp, or
hosted providers. Sessions, transcripts, and benchmark results live in a local
SQLite database. No account, no telemetry backend, no cloud round trip for your
code.

## Status

Pre-1.0, in active development: configuration and database contracts may change
between releases. Packaged public downloads are not available yet.

## License

AGPL-3.0-only.
