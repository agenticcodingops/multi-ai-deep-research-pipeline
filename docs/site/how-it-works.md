# How it works

1. The kickoff builder interviews the person, validates the answers with gates K1–K8, and writes `00-kickoff.md`. [The builder guide defines this handoff](../kickoff-builder-guide.md#a-build-session-start-to-finish). **PERSON DECIDES:** choose a framing and approve the brief before it is promoted. [The skill requires explicit approval before a refined file is replaced](../../plugins/multi-ai-research/skills/research-kickoff-builder/SKILL.md#step-5--draft-validate-promote).
2. The orchestrator reads the kickoff, resolves the dossier root, creates `00-context.md`, and produces a structured decomposition plus one staged prompt per lane. [The run guide describes these Phase 0–1 outputs](../how-to-run-a-project.md#step-3--paste-the-kickoff-prompt-then-watch-phases-01-happen). **PERSON APPROVES:** inspect the decomposition and agent assignments, request changes, or say `approved`. [The plan check is a required pause](../how-to-run-a-project.md#step-4--spot-check-the-plan-5-min--dont-skip).
3. The person pastes each prompt into its assigned browser tool and saves each full answer as `02-<lane>.md`. [The run guide calls this the only manual research step](../how-to-run-a-project.md#step-5--phase-2-the-fan-out-your-only-manual-research-step-25-min). **PERSON ACTS:** choose the permitted route for confidential material and run the tabs. [The setup guide requires a hosted or self-hosted route for a confidential decorrelated lane](../../SETUP.md#7-set-up-the-decorrelated-lane-the-one-step-people-skip).
4. Python gates check the decomposition and lane files before the workflow continues. [CI runs both gate-script test suites on Python 3.12 and 3.13](../../.github/workflows/ci.yml#L34-L58). A changed artifact must pass its gate again. [The orchestrator states the re-gate rule](../../plugins/multi-ai-research/skills/research-orchestrator/SKILL.md#the-re-gate-rule-read-first).
5. Claude cross-examines the lane outputs and writes `03-conflict-map.md`. [The master methodology defines the contradiction-matrix phase](../methodology/00-master-methodology.md#the-6-phase-pipeline). **PERSON REVIEWS:** read the conflicts before verification. [The run guide calls out this review](../how-to-run-a-project.md#step-6--back-to-cowork-contradiction-matrix-phase-3).
6. Firecrawl, Claude, and manual checks compare important claims with their cited pages, then write verified and rejected-source ledgers. [The methodology defines the Phase 4 tools and artifacts](../methodology/00-master-methodology.md#the-6-phase-pipeline). **PERSON VERIFIES:** manually open the five most important sources. [The run guide requires that check](../how-to-run-a-project.md#step-7--citation-verification-phase-4).
7. A fresh Claude context with maximum extended thinking receives the checked inputs and produces `05-dossier.md` under Chairman rules. [The Chairman may use only claims present in its inputs and must retain disputes](../methodology/00-master-methodology.md#the-chairman-role-phase-5). **PERSON REVIEWS:** read the dossier before publication. [The final review is one of the documented pause points](../how-to-run-a-project.md#checkpoints-where-the-pipeline-pauses-for-you).
8. Phase 6 transforms the dossier only into a supported deliverable and adds no new research claims. [The run guide defines the closed derivative routes](../how-to-run-a-project.md#step-9--routing-phase-6-turn-the-dossier-into-deliverables).

```mermaid
flowchart TD
    A[Person chooses framing and approves kickoff] --> B[Kickoff builder: 00-kickoff.md]
    B --> C[Orchestrator: context, decomposition, lane prompts]
    C --> D{Person approves plan}
    D --> E[Person runs independent research lanes]
    E --> F[Python gates]
    F --> G[Claude: contradiction matrix]
    G --> H{Person reviews conflicts}
    H --> I[Firecrawl, Claude, and manual source checks]
    I --> J{Person verifies key sources}
    J --> K[Fresh Chairman context: 05-dossier.md]
    K --> L{Person approves final dossier}
    L --> M[Phase 6 supported output]
```

The diagram follows the repository's numbered artifact flow and recorded human checkpoints. [The artifact convention names the files](../methodology/00-master-methodology.md#the-artifact-convention), and [the run guide names the checkpoints](../how-to-run-a-project.md#checkpoints-where-the-pipeline-pauses-for-you).
