---
title: Template overview
description: Purpose, reuse, working contract, implemented scope and open requirements of the reusable edition template
tags: [template, project, requirements]
project:
  name: agentic-edition-pipeline
  repository: https://github.com/DigitalHumanitiesCraft/agentic-edition-pipeline
method:
  name: Promptotyping
  url: https://lisa.gerda-henkel-stiftung.de/digitale_geschichte_pollin
status: complete
created: 2026-09-08
updated: 2026-11-28
---

# Template overview

The repository is a reusable template for digital edition workflows run in an AI harness. It connects maintained project knowledge with processing scripts, prompts and data contracts, and an agent uses this context to configure and adapt an edition. The template is a research preview without a stable release. `pyproject.toml` holds the current version, which `CITATION.cff`, `codemeta.json`, the README and `CHANGELOG.md` repeat.

## Conceptual basis

### Agent-supported edition workflow

An agent-supported edition workflow is an editorial workflow in which AI agents based on Large Language Models (LLMs) plan work steps, use tools and adapt their approach to intermediate results on the basis of project-specific knowledge and editorial rules. People define the goals and the agents' scope of action and take responsibility for scholarly and technical review.

### Epistemic infrastructure of the edition project

The epistemic infrastructure of the edition project is a working environment jointly shaped by editors, developers and other contributors, in which people work with AI agents to produce, examine and revise scholarly results. It connects sources, research data, documented project knowledge, tools and review procedures. Human responsibilities, provenance, justification, review status and uncertainties remain traceable.

Epistemic infrastructure as a general concept also applies to research environments without AI agents. The definition here specifies its use in an edition project with agent-supported work. It sets a design requirement for that project's working environment. The supplied processing path and correction service implement parts of this requirement, with the implemented scope and open requirements described below. The [evaluation reference](../../reference/evaluation.md) distinguishes formal checks, recognition quality and scholarly acceptance and states the evidence each needs.

## Reuse

The architecture keeps the choice of the harness model independent of the choice of processing methods. The template supplies Python scripts, a native JavaScript frontend and adapters for Gemini, OpenAI, Anthropic and Ollama. Further models, specialised OCR or HTR systems (optical character recognition, handwritten text recognition) and other machine-learning methods need a matching adapter or converter. Technology independence here means the possibility of a justified substitution, while the supplied implementation has concrete technical prerequisites.

The [knowledge index](../00_INDEX.md#fork-inheritance) describes which methods, contracts and records a fork inherits. Each edition sets its own sources, rights, editorial conventions and models. The [case comparison](lineage.md) documents the origins of the shared core.

## Working and documentation contract

[AGENTS.md](../../AGENTS.md) holds the shared working contract for every AI harness, including adapters for further methods, the separation of harness and processing models and the separate states of text quality, schema validity and scholarly acceptance. The [README](../../README.md) explains the repository and its limits, and the commands are in [SETUP.md](../../SETUP.md) and the [processing reference](../../reference/pipeline.md). The numbered scripts describe one supplied processing path and keep their names, and existing transcriptions and TEI files allow other entry points. The inspection interface and the edition model take shape with the first sample, and design accompanies the pipeline without being a mandatory step. Concrete research corpora stay in the provenance documents and never become default configuration. Knowledge documents are English, and [[decisions]] records their division into edition configuration in `knowledge/`, fixed contracts in `reference/` and template knowledge in `knowledge/template/`.

## Implemented correction contract

Version 0.10.0 added local editing of canonical transcription files through the browser and the same local API for agents. A text correction keeps the raw text, sets the page to `in_review` and creates a stored change event. Proposals have their own storage place and change neither source text nor acceptance.

Before a correction replaces the current state, the service runs deterministic quality assessment, verifies text preservation in TEI and checks the configured RelaxNG schema. Page verification and acceptance are recorded separately with [`update_review.py`](../../pipeline/update_review.py). Canonical JSON, TEI and browser data are prepared together. Conflicts discard no user input. Previous file states allow recovery, and a detected interrupted write blocks further writes until recovery. The [local review contract](../../reference/local-review.md) and the [provider records](../../reference/provider-records.md) describe the implemented contracts.

Optional annotations can bind their input text. Stale annotations are shown and block publication. Their renewal is project-specific, and the template introduces no automatic entity recognition or layout reconstruction.

The interface shows write capability, current text, raw text, change history and provenance. Synthetic tests check stored corrections through to the delivered TEI. Call records and reusable chunk calls extend the transcription path. The [offline quickstart](../../examples/offline-quickstart/README.md) starts from prepared synthetic transcriptions. A separate [0.11.0 test run](../journal.md#2026-11-15-evaluation-round-2-and-a-local-provider-run) used a local model to transcribe a synthetic PDF.

## Status and scope

Observations in the [two local video demonstrations](lineage.md#video-demonstrations-of-september-2026) informed requirements on metadata provenance, model context and annotation review. The [evaluation reference](../../reference/evaluation.md) distinguishes these observations from technical tests and scholarly review.

Scholarly acceptance takes place in each edition project. User acceptance of the template extension is a separate step. The [journal](../journal.md) records the checks performed and the pending release decision.

## Open requirements

These requirements derive from the video analysis. The base frontend and base data model do not implement them.

| Requirement | Evidence of a future implementation |
|---|---|
| Facsimile zoom and jump to the source evidence | Small script stays inspectable, and a metadata finding leads to the correct page or region |
| Independent first reading | The model text stays hidden until the reviewer's own reading is stored |
| Version status of individual findings | An unchanged old note becomes recognisable as needing review after a text change |
| Controlled comparison of model contexts | Runs on identical images with and without metadata have separate prompts and independent references |
| Semantic annotation workflow | Mentions, identities, roles and relations are modelled and checked separately |
| Provenance across execution paths | API call, harness task and deterministic derivation are traceable by their actual inputs |

The existing editor binds external annotations to text states and stores note changes. It detects no semantic contradictions in unchanged old notes. The provider logger records no arbitrary harness actions.

The evaluation reference names the observation points in the video and the limits of the requirements derived from them. A controlled model comparison, measured costs and an error rate are not available from that session.
