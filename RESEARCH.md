# Speaker diarization & LLM-enhanced transcription

<img src="assets/research-overview.svg" width="100%" alt="Research workflow from audio to reviewed transcripts" />

**M1 research internship · Université de Tours / LIFAT & Usetech’Lab · April–July 2026**

[← Back to profile](README.md)

## Research objective

Transform interview recordings into structured transcripts that preserve speaker turns and timestamps, support correction of recognition errors, and add discourse-level annotations for human review.

The two phases below belong to the same research project. Their public source is organized in separate repositories to preserve their different runtime dependencies and the provenance of each implementation.

## Workflow

| Phase | Input | Processing | Output |
| --- | --- | --- | --- |
| [1 — Diarization & transcription](https://github.com/huangxu-hub/speaker-diarization-transcription) | Audio recordings | Voice activity, speaker segmentation, embeddings and clustering, speech recognition and alignment, quality analysis | Timestamped speaker-labelled transcription |
| [2 — LLM post-correction & enrichment](https://github.com/huangxu-hub/llm-transcript-postcorrection) | Timestamped speaker-labelled Markdown | Segment normalization, conservative correction with glossary/memory, LLM discourse annotations, guards and human review | Corrected and annotated transcripts; Markdown, HTML, JSON, CSV and other exports |

## Code repositories

### Phase 1 — Automatic speech processing

[Open source files and documentation →](https://github.com/huangxu-hub/speaker-diarization-transcription)

The public repository contains recovered historical research scripts, alongside a distinct illustrative demonstration. It is not a complete reproduction of the original university repository. See its README for specific recovered files, dependencies and restrictions.

### Phase 2 — LLM-assisted post-correction

[Open source files and documentation →](https://github.com/huangxu-hub/llm-transcript-postcorrection)

This collaborative phase uses a Python pipeline and Streamlit interface for correction, discourse enrichment, segment editing and export. The original source archive was provided by collaborator [Zhihao Guo](https://github.com/zhihao-guo). The public publication adds a synthetic example, setup documentation and offline tests.

## Reproducibility and boundaries

- Phase 1 includes historical scripts and a separate demonstration; its original runtime resources are not fully reproduced.
- Phase 2 passed four offline smoke tests and a rule-only CLI run using a fictional interview. Live ILaaS inference and interactive Streamlit execution were not verified during publication.
- The combined diagram describes the research workflow, not a claim that the two recovered repositories run together automatically. End-to-end integration, including the interface format between stages, has not been validated.
- Real recordings, confidential transcripts, local correction memory, private glossary data and credentials are not published.

## Résumé en français

Projet de stage de M1 à l’Université de Tours : diarisation automatique, transcription, puis post-correction et enrichissement discur­sif assistés par LLM, avec validation humaine. Les deux dépôts présentent les différentes phases d’un même projet de recherche ; ils conservent leurs sources et documentations séparément. Les données confidentielles ne sont pas publiées.
