# Repository evidence

## Runs and measured results

- **2026-07-22:** a full six-phase use-case-8 run was the first run to exercise every 1.1.x gate on real deep-research exports. [The 1.2.0 changelog entry records the run and date](../../plugins/multi-ai-research/CHANGELOG.md#120--2026-07-22--live-run-repair-release).
- That run found 11 major defects, and its Phase 2 gate rejected all four real web lanes on formatting before the fixes. [The same release record states both results](../../plugins/multi-ai-research/CHANGELOG.md#120--2026-07-22--live-run-repair-release).
- The fixes made all four archived lane exports pass without modification and grew regression coverage from 57 to 71 tests. [The release record gives both measured outcomes](../../plugins/multi-ai-research/CHANGELOG.md#120--2026-07-22--live-run-repair-release).
- **2026-07-22:** the 1.2.1 loop-closure work raised the test count from 75 to 77, and 1.2.2 raised it from 77 to 80. [The changelog records the first increase](../../plugins/multi-ai-research/CHANGELOG.md#121--2026-07-22--loop-closure-patch), and [records the second](../../plugins/multi-ai-research/CHANGELOG.md#122--2026-07-22--second-loop-lock).
- **2026-07-23:** commit [`9d323a9`](https://github.com/agenticcodingops/multi-ai-deep-research-pipeline/commit/9d323a9) records 216 builder tests, a Python 3 requirement, two-OS CI, and marketplace validation. [The 1.3.0 changelog records that release evidence](../../plugins/multi-ai-research/CHANGELOG.md#130--2026-07-22--kickoff-builder-release).
- **2026-07-26:** a second live 1.3.0 run covered all six phases, Debate, Red Team, and a mid-run top-up. [The 1.3.1 release entry records the scope and date](../../plugins/multi-ai-research/CHANGELOG.md#131--2026-07-26--pipeline-defect-fix-release).
- That run produced 35 process findings, including 19 major findings, and the release grew the orchestrator suite from 80 to 155 tests and the builder suite from 216 to 230. [The 1.3.1 release entry records these counts](../../plugins/multi-ai-research/CHANGELOG.md#131--2026-07-26--pipeline-defect-fix-release).
- The 1.3.1 configuration scanner survived 26,840 parity-fuzz inputs against an independent oracle. [The changelog records this measured check](../../plugins/multi-ai-research/CHANGELOG.md#131--2026-07-26--pipeline-defect-fix-release).
- One recorded verification run found that four of four checked social citations resolved but did not support their attributed content. [The 1.3.1 evidence-posture entry records that incident](../../plugins/multi-ai-research/CHANGELOG.md#131--2026-07-26--pipeline-defect-fix-release).
- The setup guide records a shakedown where Phase 4 caught an unrelated arXiv citation and the contradiction matrix kept a repeated `90.2% improvement` claim as contested. [The guide describes both observed cases](../../SETUP.md#does-this-actually-work).

## Commits and pull requests

- **2026-07-19:** commit [`3d0feea`](https://github.com/agenticcodingops/multi-ai-deep-research-pipeline/commit/3d0feea) is the initial release. [The changelog identifies version 1.0.0 as the initial release](../../plugins/multi-ai-research/CHANGELOG.md#100--2026-07-19).
- **2026-07-23:** commit [`308a572`](https://github.com/agenticcodingops/multi-ai-deep-research-pipeline/commit/308a572) added the two-operating-system validation workflow, whose current matrix covers Ubuntu and Windows with Python 3.12 and 3.13. [The workflow records the matrix](../../.github/workflows/ci.yml#L34-L44).
- **2026-07-26:** merge commit [`f22b673`](https://github.com/agenticcodingops/multi-ai-deep-research-pipeline/commit/f22b673) (its message names pull request #3 from an earlier history; that number is now an issue on GitHub) added the Claude GitHub workflows. [The two workflow files contain the PR-assistant and review jobs](../../.github/workflows/claude.yml), [and the automated review job](../../.github/workflows/claude-code-review.yml).
- **2026-07-26:** commit [`405a8f6`](https://github.com/agenticcodingops/multi-ai-deep-research-pipeline/commit/405a8f6) is the recorded 1.3.1 refutation-pass hardening commit. [The plugin manifest reports version 1.3.1](../../plugins/multi-ai-research/.claude-plugin/plugin.json), and [the changelog records the release fixes](../../plugins/multi-ai-research/CHANGELOG.md#131--2026-07-26--pipeline-defect-fix-release).

No issue records or workflow-run results are stored in the repository files; GitHub holds those, and this pack does not cite them. [The CI file defines what runs but contains no run result](../../.github/workflows/ci.yml).
