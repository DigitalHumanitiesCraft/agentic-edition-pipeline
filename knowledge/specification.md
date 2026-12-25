---
title: Specification of the pipeline
description: Personas, epics and user stories of the reusable pipeline, with pointers to its requirements, functions and decisions
tags: [template, requirements, user-stories]
project:
  name: agentic-edition-pipeline
  repository: https://github.com/DigitalHumanitiesCraft/agentic-edition-pipeline
method:
  name: Promptotyping
  url: https://dhcraft.org/Promptotyping/
status: draft
created: 2026-12-25
updated: 2026-12-25
---

# Specification of the pipeline

The epics and user stories say what editors and readers want to do with an edition built from this template, including what the supplied code does not offer yet. Requirements, functions and decisions already stand in other documents, which the last three sections name. The stories change mainly in their status, while the functions change with each version.

This document describes the reusable template. The tasks of an individual edition belong in [[05_DESIGN]] and come from its own sources and readers, so a fork does not take over the stories below as its requirements ([[decisions]], ADR-013). An earlier `specification.md`, which records before 27 September 2026 name, was merged into the [[overview|template overview]].

## Epics and user stories

The stories follow Scholar-Centred Design and the [specification template](https://dhcraft.org/Promptotyping/templates/specification.md) of Promptotyping. An agent wrote them on 2026-12-25 from the documents named with each persona. No researcher has confirmed one, and no occasion for that is set. They stay proposals until editors or readers adopt or reject them.

`Today` says separately whether the supplied code meets the story, checked against the code and the tests under `tests/`. The tests use synthetic data. Whether a function helps with real sources has to be shown in an edition project ([evaluation reference](../reference/evaluation.md)).

### Personas

#### Edition lead

A researcher who edits a collection of historical or literary sources and answers for the result. Knows the material, its scripts and its gaps, sets the transcription conventions and the TEI model and decides what is published. The edition cases behind the template range over published texts, a literary estate with handwriting, typescript and print, and court records with account books and inventories. Source: the comparison in [[lineage]], the responsibilities in the [conceptual basis](template/overview.md#conceptual-basis) and the checkpoints in [AGENTS.md](../AGENTS.md).

#### Reviewing editor

A member of the edition team who reads the transcription against the image, decides on doubtful readings and gives a reason for each change. Has to keep a judgement independent of a plausible machine text. Source: the review procedure in [[03_CONTEXT]], the [local review contract](../reference/local-review.md) and the [observations from the video demonstrations](../reference/evaluation.md#evidence-from-the-video).

#### Researcher reading the edition

A scholar of the field who uses the published edition as a source, looks for documents on a question, quotes from them and analyses the encoded text with other tools. Source: the audience field in [[01_PROJECT]] and the criteria for digital editions in [[05_DESIGN]]. No use of a finished edition by such a reader is documented here, so this persona is derived from these two documents alone.

### Epic 1 A text that follows the rules of the edition

#### US-01 Transcribe by own conventions

*As an edition lead, I want the transcription to follow the conventions I set for my material, so that the text meets the standard of my edition.*

Acceptance criterion: on a pilot page I can check each convention against the text, and I can see which instructions the model received for it.

Status: proposal (agent), 2026-12-25, occasion open.

Today: partly. Step 3 combines base rules, a profile per material type, metadata and an instruction per document and records them (`test_prompt_assembly_uses_profile_metadata_and_object_override`). The conventions written in [[03_CONTEXT]] do not reach the model by themselves. Someone has to transfer them into the prompt files. Whether a model follows them shows only on the pilot.

Derivation: [prompt layers](../SETUP.md#transcription-prompt), shared core 2 in [[lineage#Shared core]].

#### US-02 Test the procedure on difficult pages

*As an edition lead, I want to try the transcription on documents I chose for their difficulties, so that I can decide whether it suits my material before the whole collection is processed.*

Acceptance criterion: the documents I named are transcribed, no other document is, and I can compare each page with its image.

Status: proposal (agent), 2026-12-25, occasion open.

Today: met. A single document can be selected (`test_main_transcribes_only_the_selected_object_from_its_manifest_images`), and a preview lists what a run would do (`test_dry_run_reports_discovery_errors_stale_and_pending_outputs`). That the pilot is inspected before the corpus run is a rule for the agent, which no script enforces.

Derivation: [pilot before a corpus run](../SETUP.md#pilot-before-a-corpus-run), review sample in [[02_DATA#Review sample]].

#### US-03 Continue from earlier transcriptions

*As an edition lead, I want to continue from transcriptions my project already has, so that earlier editorial work enters the edition with its origin recorded.*

Acceptance criterion: an existing transcription appears in the edition with unchanged text, and its origin is stated as not produced by the pipeline.

Status: proposal (agent), 2026-12-25, occasion open.

Today: partly. Transcriptions in the format of the data contract and existing TEI enter the pipeline (`test_offline_quickstart_builds_verified_frontend_in_fresh_process`, `test_tei_matching_its_report_and_external_tei_are_published`). Plain text and PAGE XML need a converter that each edition writes.

Derivation: [transcriptions produced outside step 3](../reference/data-contract.md#transcriptions-produced-outside-step-3), ADR-002 in [[decisions]].

#### US-04 Encode what the research question needs

*As an edition lead, I want persons, places and their roles encoded by rules I have set, so that the edition can answer the question for which I edit the sources.*

Acceptance criterion: for a chosen document I can check each encoded name against its passage and see who assigned the identity and on what evidence.

Status: proposal (agent), 2026-12-25, occasion open.

Today: not met. The base TEI contains pages, paragraphs, line breaks and transcription markers. Entities, roles and relations need an extension by the edition.

Derivation: semantic annotation workflow in [[overview#Open requirements]], [claims of semantic annotation](../reference/tei-mapping.md#claims-of-semantic-annotation), [[04_TEI_MAPPING]].

### Epic 2 Reading the text against the source

#### US-05 Compare text and image

*As a reviewing editor, I want to hold each page of the text against its image, so that I can judge every reading by the source.*

Acceptance criterion: for any page I see image and text together and can make out the letters of a doubtful word in the image.

Status: proposal (agent), 2026-12-25, occasion open.

Today: partly. The viewer in `docs/js/app.js` shows both side by side, each scrolling on its own, and turns their pages together, and step 6 refuses an image that differs from the transcribed one (`test_frontend_blocks_facsimile_bytes_that_differ_from_tei_provenance`). It offers no enlargement and no way from a word to its place in the image. No test checks the side-by-side view.

Derivation: facsimile zoom in [[overview#Open requirements]].

#### US-06 Read before seeing the machine text

*As a reviewing editor, I want to record my own reading of a page before I see the text of the model, so that a plausible machine reading does not steer mine.*

Acceptance criterion: on a chosen page the machine text stays hidden until my reading is stored, and both can then be compared.

Status: proposal (agent), 2026-12-25, occasion open.

Today: not met. The viewer has no such mode, and the edition has to arrange separate views.

Derivation: independent first reading in [[overview#Open requirements]], [[03_CONTEXT#Source comparison and reference formation]].

#### US-07 Know where to look first

*As a reviewing editor, I want to see which pages show signs of a faulty transcription and why, so that I can begin with the doubtful ones in a large collection.*

Acceptance criterion: for a document I can name the pages with a finding and the reason for each before I have read the whole text.

Status: proposal (agent), 2026-12-25, occasion open.

Today: partly. Step 4 writes rule findings, page statistics and an overall status to `data/processed/validated/` (`test_status_mapping_decision_tree`). Catalogue and viewer show the human review state and none of these findings.

Derivation: [validated file](../reference/data-contract.md#validated-file), quality signals of the case SZD in [[lineage#Contributions to the template]].

#### US-08 Correct a reading with a reason

*As a reviewing editor, I want to change a reading, give my reason and keep the earlier reading, so that colleagues can follow the change and disagree with it.*

Acceptance criterion: after my correction I can read the machine text, the earlier and the new reading, my reason and my name, and the TEI contains the new reading.

Status: proposal (agent), 2026-12-25, occasion open.

Today: met in the local editor (`test_persists_real_stages_and_preserves_original`, `test_edit_chain_and_page_targets`). Names are declared by the person and not authenticated. TEI that was enriched elsewhere cannot be corrected this way (`test_enriched_tei_is_preserved`).

Derivation: [local review contract](../reference/local-review.md), ADR-012 in [[decisions]].

#### US-09 Notice outdated findings

*As a reviewing editor, I want to see which notes and annotations were made for an earlier reading, so that I do not rely on a remark whose text has changed.*

Acceptance criterion: after I change a reading, every note and annotation that referred to the earlier text is marked for review.

Status: proposal (agent), 2026-12-25, occasion open.

Today: partly. Annotations bound to the text are marked as outdated and block publication (`test_optional_annotations_become_stale`, `test_annotations_need_verifiable_current_binding`). An older note stays unmarked.

Derivation: version status of individual findings in [[overview#Open requirements]], [notes after a correction](../reference/local-review.md#notes-and-reference-status-after-a-correction).

### Epic 3 Answering for what is published

#### US-10 State who has checked a page

*As an edition lead, I want to record for each page whether a person has checked and accepted it, so that I can answer for the state of the text.*

Acceptance criterion: for any page I can name its state, who set it and when, and a later change of the text takes the acceptance back.

Status: proposal (agent), 2026-12-25, occasion open.

Today: met. Each step is recorded with name and time, an agent cannot accept a page, and a correction reopens it (`test_human_transition_records_actor_timestamp_and_previous_state`, `test_agent_cannot_record_a_human_decision`, `test_reopens_accepted_and_rejects_stale_version`). Verification and acceptance are recorded with a command and not in the viewer.

Derivation: [human review state](../reference/data-contract.md#human-review-state), shared core 4 in [[lineage#Shared core]].

#### US-11 Publish only what is accepted

*As an edition lead, I want only accepted documents to become public, so that no reader takes an unchecked machine text for the edition.*

Acceptance criterion: a document with a page I have not accepted does not appear on the public site, and I am told which document is held back.

Status: proposal (agent), 2026-12-25, occasion open.

Today: met for the supplied publication on GitHub Pages (`test_publication_requires_human_acceptance`, `test_hand_edited_accepted_attribute_does_not_pass_the_gate`). One document that is not accepted holds back the whole edition. Rights to texts and images are not checked and remain with the edition lead. A public fork shows its transcriptions in the repository before acceptance unless they are excluded.

Derivation: [publication gate](../reference/pipeline.md#publication-gate), [review and publish](../SETUP.md#review-and-publish).

### Epic 4 Working with the published edition

#### US-12 Find documents on a question

*As a researcher reading the edition, I want to find the documents in which a word or name occurs, so that I can collect the evidence for my question.*

Acceptance criterion: for a word I know to occur in two documents, a search names both and leads me to the pages.

Status: proposal (agent), 2026-12-25, occasion open.

Today: not met. The catalogue filters by title, shelfmark, date, language and state (`filterCatalog` in `docs/js/app.js`). The texts are not searched.

Derivation: search index in [[05_DESIGN#Further project-specific components]].

#### US-13 See what is uncertain in the text

*As a researcher reading the edition, I want to see which words are uncertain, illegible, deleted or added in the source, so that I do not quote a doubtful reading as certain.*

Acceptance criterion: on a page with an uncertain word, a gap, a deletion and an insertion, I can recognise each of them in the reading view.

Status: proposal (agent), 2026-12-25, occasion open.

Today: met for the marks of the [base mapping](../reference/tei-mapping.md#body). The viewer shows each with a sign of its own and explains the signs below the text (`test_the_reading_view_names_every_mark`), and the plain-text export repeats the markers of the transcription (`test_uncertain_deleted_added_and_illegible_text_stay_distinct`). Further elements of an enriched TEI, such as `choice` or `supplied`, stay undistinguished until the edition adds them. No reader has tried the signs.

Derivation: transcription conventions in [[03_CONTEXT#Transcription conventions]].

#### US-14 Judge how reliable a text is

*As a researcher reading the edition, I want to know how a text came about and who has checked it, so that I can decide what I may base on it.*

Acceptance criterion: for an open document I can say whether a machine produced the text, whether a person accepted it and which corrections were made.

Status: proposal (agent), 2026-12-25, occasion open.

Today: met. The viewer shows the review state and, on demand, the origin and the corrections recorded in the TEI (`mountReview` in `docs/js/review-editor.js`). The state holds for the document, and the published view does not show it per page. No test checks this display.

Derivation: [stored corrections](../reference/tei-mapping.md#stored-corrections), TEI provenance in [[05_DESIGN#Supplied components]].

#### US-15 Quote a passage and reuse the text

*As a researcher reading the edition, I want to cite a page so that others find it and take the encoded text with me, so that my argument can be checked and the text analysed further.*

Acceptance criterion: a link I note leads another person to the same page, the edition tells me how to cite it and under which licence, and I can download the TEI of the document.

Status: proposal (agent), 2026-12-25, occasion open.

Today: partly. TEI and plain text can be downloaded (`test_offline_quickstart_builds_verified_frontend_in_fresh_process` checks the TEI), and each document has an address. A page has none, and the viewer shows neither a citation nor the licence, which stands only in the TEI header.

Derivation: citation and identifiers in [[01_PROJECT]], interfaces and export in [[05_DESIGN#Criteria for digital editions]].

### What the epics leave out

Layout reconstruction, a critical apparatus and the comparison of model contexts have no story, because the documents read name them as extensions or as questions of method and describe no reader who needs them. Costs, credentials and recovery after an interrupted save are conditions of operation and stand in the references below.

## Requirements

The binding requirements on the shared core are listed in [[lineage#Shared core]], the requirements without an implementation in [[overview#Open requirements]]. The rules each file has to meet stand in the [data contract](../reference/data-contract.md), the [TEI base mapping](../reference/tei-mapping.md) and the [local review contract](../reference/local-review.md).

## Range of functions

The [README](../README.md#workflow-components) names the supplied components, the [processing reference](../reference/pipeline.md) their commands and outputs. The components of the viewer are listed in [[05_DESIGN#Supplied components]], and [[overview#Status and scope]] states how far they have been tried.

## Decisions

Decisions with context and rationale stand in [[decisions]].
