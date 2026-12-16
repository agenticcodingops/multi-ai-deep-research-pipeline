# Roadmap

Planned work. Nothing on this page is built yet, and it has no date.

## Spec-driven delivery

Status: **planned**.

This will not be another spec-driven development tool. It will integrate existing open-source ones, such as the BMAD Method, GSD (Get Shit Done) and GitHub Spec Kit, and use more than one of them on the same piece of work:

1. **Some build the context.** For example, the BMAD Method can produce rich documentation and a design for the solution.
2. **One is the target.** For example, GSD or GitHub Spec Kit takes that context and turns it into the specs to implement.
3. **[software-factory](https://github.com/agenticcodingops/software-factory) executes them.** It is planned to support more than one spec-driven framework for planning and tracking the work.

```mermaid
flowchart LR
    research["Research<br/>verified dossier"] --> context["Plan: build the context<br/>for example BMAD Method"]
    context --> specs["Plan: write the specs<br/>for example GSD or GitHub Spec Kit"]
    specs --> build["Build: execute and track<br/>software-factory"]
```

The reasoning is the same as for running several research services on one question. Several spec-driven tools can raise both the volume and the quality of the specs, which gives agents more context and leaves them fewer assumptions to make while they implement.

What exists today is narrower: the [spec-driven overlay](methodology/02-overlay-spec-driven-dev.md), and the Phase 6 handoff of a dossier to the spec-driven tool you use.
