# Quick Start

## Install dependencies

```bash
uv sync
pnpm install
```

## Run validation

```bash
uv run pytest tests/deepagents_video_maker -q
uv run python scripts/deepagents_video_maker.py --check
```

## Start LangGraph dev server

```bash
pnpm agent:dev
```

## Conventions

- Python commands should use `uv run ...`.
- Node commands should use `pnpm ...`.
- Copy `.env.example` to `.env` and fill in required keys before running model-backed flows.
- `ORCHESTRATOR_SKILLS_ROOT` points to the repository root and is auto-set by `agent.py`.
