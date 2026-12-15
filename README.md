# uTiempo

uTiempo is a mobile training timer built with .NET MAUI and Blazor Hybrid. It helps athletes define reusable interval-training programs and perform them with audible signals and optional metronome guidance.

## Features

The initial release focuses on two areas:

- **Program Management:** create, view, edit, duplicate, and delete training programs. Programs contain ordered sections and intervals, section repetitions, preparation periods, and per-interval settings.
- **Training Playback:** automatically run a saved program with phase timing, progress display, start and countdown signals, and fractional-progress signals.

Programs are stored locally and remain available after the application is closed. Metronome guidance is a separate increment tracked in [GitHub issue #9](https://github.com/za9cser/uTiempo/issues/9).

### Planned later

- Pause, resume, stop, and restart playback controls.
- Background and lock-screen playback.
- Program import/export and synchronization.
- Multi-athlete stopwatch with laps and split starts.

## Technology

- .NET 11
- .NET MAUI
- Blazor Hybrid
- Local JSON persistence

## Architecture

The solution follows Onion Architecture with four projects:

- `uTiempo.Domain` — training concepts and business rules.
- `uTiempo.Application` — use cases and ports for persistence, clocks, and audio.
- `uTiempo.Infrastructure` — JSON storage and platform adapters.
- `uTiempo` — MAUI and Blazor user interface.

Each training program is stored as a separate versioned JSON document in the platform application-data directory. Persistence is hidden behind an application-layer repository, and writes use atomic replacement to protect previously saved data.

See the [architectural foundation ADR](docs/adr/0001-architectural-foundation.md) and [domain glossary](GLOSSARY.md) for the agreed decisions and vocabulary.

## Development

The Windows application can be built with:

```bash
dotnet build src/uTiempo/uTiempo.csproj -f net11.0-windows10.0.19041.0
```

The implementation plan is tracked in [GitHub issue #1](https://github.com/za9cser/uTiempo/issues/1).

## Agent skills

This repository uses Matt Pocock's engineering and productivity skills through Kimi Code. Project skills live in `.agents/skills/`; issue-tracker, triage-label, and domain-documentation conventions are described in `AGENTS.md` and `docs/agents/`.
