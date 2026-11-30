# Overview

Several AI research tools can repeat the same error, and a citation can resolve while failing to support the claim attached to it. [The methodology records both risks](../methodology/00-master-methodology.md#hallucination--correlation-floor--keep-this-calibrated).

This repository is for a person who needs a research result that can be checked before it becomes a software specification, article, video, presentation, ebook, health-content draft, or decision brief. [The master methodology lists these output routes](../methodology/00-master-methodology.md#cross-references).

It packages three Claude skills as one plugin. [The README names the kickoff builder, orchestrator, and requirements check](../../README.md#install). The kickoff builder turns an interview into a validated brief. [Its guide describes the brief and K1–K8 validation](../kickoff-builder-guide.md#a-build-session-start-to-finish). The orchestrator decomposes the question, sends work to independent AI lanes, compares their answers, verifies important citations, synthesises a dossier, and routes that dossier to a selected output. [The six phases and artifacts are defined here](../methodology/00-master-methodology.md#the-6-phase-pipeline).

People still make the consequential choices. [The run guide lists five pause points for approval, manual research, conflict review, source checks, and final review](../how-to-run-a-project.md#checkpoints-where-the-pipeline-pauses-for-you).

In the software lifecycle, this repository sits at **Research and Plan**. [For software projects, Phase 6 moves the approved dossier into `docs/research/` before Spec Kit or Kiro consumes it](../methodology/00-master-methodology.md#the-artifact-convention).
