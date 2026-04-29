# Roadmap

## M1: Stabilize research → script

Goal: make the current runnable pipeline reliable enough for daily development and demos.

Typical work:

- Python test and CLI check reliability.
- Artifact gate documentation and tests.
- CI coverage for quick-start validation.

## M2: Web UI and HITL workflow

Goal: make the LangGraph-backed UI usable for real sessions.

Typical work:

- Reliable `pnpm agent:dev` workflow.
- Clear tool-call and subagent activity display.
- Human-in-the-loop approval behavior and diagnostics.

## M3: Assets/rendering integration boundary

Goal: define the handoff boundary for future assets, assembly, and rendering.

Typical work:

- Boundary docs for in-repo versus external responsibilities.
- Handoff artifact schema.
- Future implementation issue breakdown.
