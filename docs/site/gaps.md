# Questions the repository cannot answer

Each question below remains unanswered by the files in this repository. [The repository describes itself as a living methodology whose toolchain changes](../methodology/00-master-methodology.md#master-methodology--multi-ai-research-pipeline).

## Adoption and users

- How many people have installed the plugin?
- How many people have completed a dossier?
- Who uses it outside the author's recorded runs?
- Which use cases are used most often?
- How often do people abandon a run, and at which phase?

The repository contains setup and run instructions but no adoption or user telemetry. [The README provides installation and start paths](../../README.md#where-to-start).

## Outcomes and comparison

- Does the pipeline improve factual accuracy against a defined baseline?
- How often does the decorrelated lane find an error that the other lanes miss?
- How often does Phase 4 reject a load-bearing citation across completed projects?
- How often does the final dossier change a person's decision?
- How does the result compare with one model, one human researcher, or another research workflow?
- What are the precision and recall of each mechanical gate on an independent corpus?

The changelog reports defects and test counts, but it does not provide an independent outcome study. [The release history records engineering evidence](../../plugins/multi-ai-research/CHANGELOG.md).

## Time and cost

- What is the measured median end-to-end run time across projects?
- How much active human time does each phase require in real use?
- What is the measured cost per completed dossier?
- How often do reruns or top-ups change the expected time and cost?

The repository gives a typical 90–120 minute estimate and dated subscription ranges, not a run dataset. [The README gives the time estimate](../../README.md#where-to-start), and [the setup guide dates its price table](../../SETUP.md#1-accounts--subscriptions).

## Operations and maintenance

- Which GitHub Actions runs passed or failed for each release?
- Which defects have open GitHub issues?
- What release and support policy applies after version 1.3.1?
- Which exact Claude Code, Claude Desktop, browser, and connector versions are supported?
- Who reviews future methodology changes, and what evidence is required before release?

The workflow defines CI inputs and commands but does not store run outcomes or a support matrix. [The CI workflow contains the tested Python matrix and commands](../../.github/workflows/ci.yml).

## Governance and data handling

- What retention policies apply at each external AI provider?
- Which regions and providers meet a particular organisation's confidentiality rules?
- What threat model covers copied prompts, browser exports, MCP connectors, and stored dossiers?
- Who is accountable when a person approves a disputed or unverified claim?
- What accessibility, bias, and language evaluations have been run on the workflow?

The repository tells the operator to choose a confidential-data route, but it does not certify a provider, region, or organisation's compliance. [The setup guide places that decision on the route used](../../SETUP.md#7-set-up-the-decorrelated-lane-the-one-step-people-skip).
