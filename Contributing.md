# Contributing

Thanks for contributing to `deepagents-video-maker`.

## First-time setup

```bash
uv sync
pnpm install
```

## Before opening a PR

Run the core checks:

```bash
uv run pytest tests/deepagents_video_maker -q
uv run python scripts/deepagents_video_maker.py --check
```

If your change only touches docs, explain any skipped runtime validation in the PR description.

## Finding work

Good places to start:

- Issues labeled `good first issue`.
- Issues labeled `help wanted`.
- M1 documentation or test hardening tasks.

## Pull request expectations

- Keep scope narrow.
- Link the issue being fixed.
- Include validation commands and results.
- Preserve existing command conventions: `uv run ...` for Python, `pnpm ...` for Node.
