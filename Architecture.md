# Architecture

## Main directories

| Path | Purpose |
| --- | --- |
| `src/deepagents_video_maker/` | DeepAgents Producer factory, controller, typed tools, artifact gates, session/state helpers. |
| `skills/video-maker/` | Business knowledge markdown: milestones, agent prompts, ratify rules. |
| `.deepagents/skills/` | Subagent skill wrappers loaded by the DeepAgents runtime. |
| `web-ui/` | Next.js chat UI connected to the LangGraph dev server. |
| `scripts/deepagents_video_maker.py` | CLI entry point. |
| `scripts/smoke_skills_research_script.py` | Deterministic typed-tool smoke test. |
| `tests/deepagents_video_maker/` | Python unit and regression tests. |

## Current milestone flow

```text
Producer/controller
  ├─ research milestone
  │   └─ research artifacts
  └─ script milestone
      └─ script artifacts + ratify gates
```

## Boundary notes

The Producer should remain controller-oriented. Rendering-specific projects such as `pipeline-cli` and `remotion-template` are treated as future standalone projects or external dependencies unless explicitly re-scoped.
