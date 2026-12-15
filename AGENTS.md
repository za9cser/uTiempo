# uTiempo agent guide

## Project overview

uTiempo is a mobile training timer built with .NET 11, .NET MAUI, and Blazor Hybrid. The initial scope is Program Management and automatic Training Playback; the multi-athlete stopwatch is a separate future context.

Use the canonical terms in `GLOSSARY.md` for code, tests, documentation, and issues. Read relevant ADRs before changing architecture or persistence.

## Architecture

ADR 0001 defines the target four-project Onion Architecture:

- `uTiempo.Domain`: Training Program concepts and business rules; no dependencies on other application layers.
- `uTiempo.Application`: use cases and ports for persistence, clocks, and audio; depends only on Domain.
- `uTiempo.Infrastructure`: JSON persistence and platform adapters; implements Application ports.
- `uTiempo`: MAUI/Blazor UI and dependency-injection composition root.

Only the UI project exists initially. Introduce the other projects with the first vertical slice rather than creating empty scaffolding in advance.

Keep Domain and Application independent of MAUI, Blazor, JSON serializers, and filesystem APIs. UI components must not contain persistence, playback progression, or timing rules. Store each Training Program as a separate versioned JSON document behind the Application repository, using atomic replacement.

## Build and verification

Build the Windows application with:

```bash
dotnet build src/uTiempo/uTiempo.csproj -f net11.0-windows10.0.19041.0
```

Use public Application use cases as the primary automated testing seam. Test Program Management with an in-memory repository and Training Playback with fake monotonic clocks and audio players. Verify JSON adapters through the repository contract; keep platform-specific filesystem and audio checks thin.

The repository has no automated tests initially. Add the test projects established by issue #1 with the first implementation slice, then run all relevant tests before completing a change.

## Implementation workflow

The core Program Management and Training Playback specification is GitHub issue #1. Metronome guidance is specified separately in issue #9. Implementation tickets are sub-issues of their respective specifications. Respect native blocking relationships and work only on tickets whose blockers are complete. Use TDD for vertical slices and keep Metronome guidance, playback controls, background execution, import/export, synchronization, and stopwatch functionality out of scope unless their tickets explicitly include them.

## Agent skills

### Issue tracker

Issues and specs are tracked in GitHub Issues using the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Use the five default triage labels without renaming them. See `docs/agents/triage-labels.md`.

### Domain docs

Use the single-context layout: root `GLOSSARY.md` and `docs/adr/`. See `docs/agents/domain.md`.
