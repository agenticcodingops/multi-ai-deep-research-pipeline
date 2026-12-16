# How it works

Plugin 1.3.1 is a research pipeline. It covers the Research stage, and Phase 6 hands the finished dossier to whatever deliverable the use case names. That handoff is the Plan stage for spec-driven work. This repository does not build, test, deploy, or observe the software that research describes.

## Current flow

The kickoff builder interviews the operator, offers three or four framings, and writes `00-kickoff.md`. The requirements check, when a requirements file is present, audits that file and returns GREEN, AMBER, or RED before decomposition. The orchestrator session in Cowork or Claude Code then walks the phases. It prepares Phase 2 and runs Phase 4 itself. The operator runs each research lane on that lane's own surface. After Phase 1 the operator approves the plan. After Phase 5 the operator reads the dossier before publishing.

Debate, Red Team, and First Principles are not in the diagram. Overlay 13 selects them. First Principles changes the Phase 1 prompt. Debate is a blocking pass at Phase 2.5 and needs the decorrelated lane. Red Team is a blocking pass at Phase 4.5 and needs that same lane. The Decision Brief replaces the usual Phase 5 shape when overlay 13 is active.

```mermaid
flowchart LR
  kickoff["Research: kickoff interview writes 00-kickoff.md"] --> conductor["Research: orchestrator session"]
  conductor --> p1["Research: Phase 1 decomposition"]
  p1 --> approve["Research: operator approves the plan"]
  approve --> lanes["Research: Phase 2 on each lane surface"]
  lanes --> matrix["Research: Phase 3 contradiction matrix"]
  matrix --> cites["Research: Phase 4 citation check"]
  cites --> dossier["Research: Phase 5 dossier"]
  dossier --> read["Research: operator reads the dossier"]
  read --> route["Plan: Phase 6 routes the dossier into a deliverable"]
```

The arrows are the order of a run that does not select overlay 13. They are not a promise that every workspace has the same lanes.

Phase 2 accepts only Perplexity, Gemini, Grok, Claude, ChatGPT, DecorrelatedLane, NotebookLM, Elicit, and Consensus. DecorrelatedLane is DeepSeek. A kickoff needs at least three runnable lanes, and at least two of those are evidence or decorrelated. Scite is a Phase 4 check for health citations, not a research lane.

Use case 1 is the spec-driven overlay. Phase 6 copies the dossier into the repository and hands it to Spec Kit, Kiro, or cc-sdd. Those files describe that handoff, which is what exists today. A wider spec-driven delivery flow is planned and not built: see the [roadmap](../ROADMAP.md#spec-driven-delivery).

Sources: [kickoff builder](../../plugins/multi-ai-research/skills/research-kickoff-builder/SKILL.md), [requirements check](../../plugins/multi-ai-research/skills/research-requirements-check/SKILL.md), [orchestrator](../../plugins/multi-ai-research/skills/research-orchestrator/SKILL.md), [kickoff contract](../../plugins/multi-ai-research/skills/research-kickoff-builder/references/kickoff-contract.md), [deliberation overlay](../methodology/13-overlay-deliberation-modes.md), [how to run a project](../how-to-run-a-project.md).
