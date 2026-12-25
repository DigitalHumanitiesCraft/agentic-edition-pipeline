# Agentic Edition Pipeline

> Research preview, version 0.11.0, reviewed: the last independent agent review of that version found no material problem left, later changes on `main` have not been reviewed as a whole, and no person has validated it. There is no stable release. The template itself is tested only on synthetic data. Earlier development runs in separate repositories used historical documents, but no edition project has yet completed and accepted a run with real sources, a real provider, rights clearance and scholarly review. The Agentic Edition Pipeline is a research prototype developed with coding agents. It is a repository template for digital edition workflows that an AI harness operates. The template is under active development. It is not a finished or supported product, and its results need checking before any reuse. Feedback belongs in the [issues of the repository](https://github.com/DigitalHumanitiesCraft/agentic-edition-pipeline/issues).

In a fork, the agent uses its harness to read the repository, run tools and change files. The template combines a knowledge base for the edition's decisions with Python scripts, prompts and data contracts for image transcription, quality assessment, TEI-XML generation, local correction and static publication.

The [conceptual basis](knowledge/template/overview.md#conceptual-basis) defines an agent-supported edition workflow and the epistemic infrastructure of the edition project, including human responsibility for scholarly and technical review.

The deterministic workflow and the local correction service have automated tests. Transcription quality, project-specific annotations and scholarly acceptance need evidence from the individual edition, as described in the [evaluation reference](reference/evaluation.md).

## Quickstart

Install Python 3.11+ and [uv](https://docs.astral.sh/uv/), then run `uv sync --locked`. The initial installation may need network access. Once the dependencies are available, the [quickstart](examples/offline-quickstart/README.md) builds a synthetic edition offline without an API key or research data.

```console
uv run python examples/offline-quickstart/run.py
```

The [quickstart guide](examples/offline-quickstart/README.md) explains the isolated workspace, the preview command and what the run verifies.

For a real edition, fork the [repository](https://github.com/DigitalHumanitiesCraft/agentic-edition-pipeline) and follow [SETUP.md](SETUP.md). The [video tutorial](https://youtu.be/krL-xMxTa_c) *Agentic Edition Pipeline mit GPT-6 Astra | Live-Demo* records an earlier development session with adaptation and review on historical documents. The documentation here describes the current state.

## Workflow components

Each component can be used on its own when the inputs match. The script numbers name the supplied processing path.

| Task | Supplied component | Input |
|---|---|---|
| Prepare page images | PDF rasterization or remote-image download | Ordered source pages |
| Inventory the corpus | Source and metadata inventory | Declared document boundaries |
| Transcribe | Image-based OCR/HTR through a Large Language Model (LLM) provider | Inventory, page images and a tested prompt |
| Assess text quality | Rules and an optional text-only LLM judge | Transcription JSON under the data contract |
| Generate base TEI | Deterministic mapping with a text-preservation check | Current quality assessment and project fields |
| Inspect and correct | Static viewer and a local write service | Generated edition data |
| Publish | Publication gate and static site build on GitHub Pages | Rights clearance and human acceptance |

Existing transcription JSON enters at quality assessment and existing checked TEI at the frontend build. Other formats need a converter. The [processing reference](reference/pipeline.md) lists commands, options and outputs.

## Models and methods

The model that runs the AI harness and the models the processing scripts call are configured independently. The supplied adapters connect Gemini, OpenAI, Anthropic and Ollama, and other LLMs, specialist OCR/HTR engines or machine-learning methods enter through an adapter or format converter that satisfies the same data and provenance contracts. Base TEI generation calls no model. Named entities, authority links and document-specific layout need an explicitly implemented extension.

The frontend shows facsimiles beside the text, review states, provenance and TEI downloads. Once an edition fork has enabled GitHub Pages and passed the publication gate, Pages serves it read-only. The template repository itself has no Pages site. Corrections go through the local service, which writes version-checked changes into the repository files and leaves committing, pushing and acceptance to the responsible people.

## Documentation

- [Setup for an edition](SETUP.md)
- [Agent working contract](AGENTS.md) and [knowledge index](knowledge/00_INDEX.md)
- [Processing reference](reference/pipeline.md) and [evaluation reference](reference/evaluation.md)
- [Data contract](reference/data-contract.md), [base TEI mapping](reference/tei-mapping.md), [local corrections](reference/local-review.md) and [provider records](reference/provider-records.md)
- [Schema selection](schemas/README.md) and [template overview](knowledge/template/overview.md)

## Licence and citation

Code is licensed under the [MIT License](LICENSE). Documentation and knowledge documents are licensed under CC BY 4.0. Third-party research data keeps its own rights.

Created by [Christopher Pollin](https://github.com/chpollin), [Digital Humanities Craft](https://github.com/DigitalHumanitiesCraft). Cite the repository with [CITATION.cff](CITATION.cff).
