<div align="center">
  <img src="assets/hero.svg" width="100%" alt="Huang Xu — AI and intelligent systems; speech, machine learning, knowledge and reasoning" />
</div>

**M2 Computer Science · Université Paris Cité** · Paris, France  
I work on speech processing and combinatorial optimization. I’m looking for a research internship in AI, with a particular interest in recommendation systems and intelligent agents.

[Research](#interview-transcription) · [Optimization](#multi-day-route-optimization) · [More projects](#more-projects) · [En français](#en-français)

## Interview transcription

**Université de Tours · LIFAT & Usetech’Lab** · April–July 2026

Who said what, and where should a reviewer listen again? During my M1 internship, I worked on speaker diarization and transcription. I aligned Whisper word timestamps with speaker turns and flagged possible overlapping speech for review.

<a href="https://github.com/huangxu-hub/huangxu-hub/blob/main/RESEARCH.md"><img src="assets/research-overview.svg" width="100%" alt="Interview audio, speaker diarization and transcription, LLM-assisted correction and human review" /></a>

| Stage | Implementation |
| --- | --- |
| [**1 · Speech processing**](https://github.com/huangxu-hub/speaker-diarization-transcription/tree/main/historical-research) | My focus was speaker segmentation, clustering and alignment. Inspect the Python code for [word-to-speaker alignment](https://github.com/huangxu-hub/speaker-diarization-transcription/blob/main/historical-research/scripts/generic_merge_words_diarization.py) and [overlap detection](https://github.com/huangxu-hub/speaker-diarization-transcription/blob/main/historical-research/scripts/detect_speech_overlap_candidates.py). |
| [**2 · Transcript review**](https://github.com/huangxu-hub/llm-transcript-postcorrection) | [Zhihao Guo](https://github.com/zhihao-guo) developed the post-correction application. Reviewers can compare LLM suggestions with the original text, edit speaker turns and export annotations. |

[Research overview and reproducibility notes](https://github.com/huangxu-hub/huangxu-hub/blob/main/RESEARCH.md) · [Synthetic interview](https://github.com/huangxu-hub/llm-transcript-postcorrection/blob/main/examples/synthetic_interview.md) · [Offline tests](https://github.com/huangxu-hub/llm-transcript-postcorrection/blob/main/tests/test_offline.py)

## Multi-day route optimization

<a href="https://github.com/zhihao-guo/CO_Projet_Zhihao_Xu"><img src="assets/multiday-routing.svg" width="100%" alt="Multi-day routing in Java using greedy construction, local search and iterated local search" /></a>

In this joint Java project with Zhihao Guo, we compared three algorithms for choosing which stops to visit while respecting opening hours, daily distance limits and overnight hotel connections.

**Iterated local search scored higher on 35 of 36 instances** and tied on the remaining instance compared with standard local search. It also took longer on all 36. We compared mean scores over 10 runs per method and instance.

[Source code](https://github.com/zhihao-guo/CO_Projet_Zhihao_Xu/tree/main/src/solver) · [Experiment setup](https://github.com/zhihao-guo/CO_Projet_Zhihao_Xu/blob/main/src/Main.java) · [Results for all 36 instances](https://github.com/zhihao-guo/CO_Projet_Zhihao_Xu/blob/main/solutions/results.csv)

## More projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/huangxu-hub/box-office-prediction"><img src="assets/box-office.svg" alt="Box-office prediction | machine learning" width="100%" /></a>
<br/><b><a href="https://github.com/huangxu-hub/box-office-prediction">Box-office prediction ↗</a></b><br/>
I cleaned the film data, explored revenue patterns and wrote the group report. The public random forest implementation is an AI-assisted reconstruction.
</td>
<td width="50%" valign="top">
<a href="https://github.com/huangxu-hub/cinema-knowledge-graph"><img src="assets/knowledge-graph.svg" alt="Cinema knowledge graph | semantic web" width="100%" /></a>
<br/><b><a href="https://github.com/huangxu-hub/cinema-knowledge-graph">Cinema knowledge graph ↗</a></b><br/>
Zhihao Guo and I modelled films, people and cinemas in RDF/RDFS. <a href="https://github.com/huangxu-hub/cinema-knowledge-graph/blob/main/cinema-queries.sparql">Seven SPARQL operations</a> query and update the graph.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/huangxu-hub/vehicle-routing-optimization"><img src="assets/routing.svg" alt="Vehicle routing | combinatorial optimization" width="100%" /></a>
<br/><b><a href="https://github.com/huangxu-hub/vehicle-routing-optimization">Vehicle routing optimization ↗</a></b><br/>
Java implementation of CVRP construction heuristics, nearest neighbor and Clarke–Wright savings. Historical source files and verification notes.
</td>
<td width="50%" valign="top">
<a href="https://github.com/huangxu-hub/rag-document-retrieval"><img src="assets/rag.svg" alt="RAG prototype | document retrieval" width="100%" /></a>
<br/><b><a href="https://github.com/huangxu-hub/rag-document-retrieval">Document retrieval with RAG ↗</a></b><br/>
AI-assisted learning prototype: text chunking, cosine similarity, citations and optional pgvector/LLM integration. Includes offline tests.
</td>
</tr>
</table>

**Other collaborative work:** [Hackathon project](https://github.com/beieb/hackaton).

## Technical toolbox

**Programming &amp; workflow**

<img src="assets/badge-0.svg" alt="Python" /> <img src="assets/badge-1.svg" alt="Java" /> <img src="assets/badge-2.svg" alt="Git" /> <img src="assets/badge-3.svg" alt="Jupyter" />

**Data &amp; machine learning**

<img src="assets/badge-4.svg" alt="NumPy" /> <img src="assets/badge-5.svg" alt="pandas" /> <img src="assets/badge-6.svg" alt="scikit-learn" />

**Speech &amp; knowledge representation**

<img src="assets/badge-7.svg" alt="pyannote.audio" /> <img src="assets/badge-8.svg" alt="Whisper" /> <img src="assets/badge-streamlit.svg" alt="Streamlit" /> <img src="assets/badge-9.svg" alt="RDF / RDFS" /> <img src="assets/badge-10.svg" alt="SPARQL" />

## Research &amp; education

| Period | Institution &amp; focus |
| --- | --- |
| 2026–present | **Université Paris Cité** — Master 2 Informatique; intelligent agents, argumentation, learning and automated planning |
| Apr–Jul 2026 | **Université de Tours / LIFAT & Usetech’Lab** — M1 research internship; diarization, transcription and LLM-assisted post-correction |
| 2025–2026 | **Université de Tours** — Master 1 Informatique, ISA; AI, semantic web, data storage and combinatorial optimization |

## En français

Étudiante en **M2 Informatique à l’Université Paris Cité**, je recherche un stage de recherche en IA. Je m’intéresse particulièrement aux systèmes de recommandation et aux agents intelligents.

À Tours, j’ai travaillé sur la diarisation et l’alignement des mots avec les tours de parole. [Le projet de stage](https://github.com/huangxu-hub/huangxu-hub/blob/main/RESEARCH.md) comprend aussi un outil de post-correction par LLM développé par Zhihao Guo. En optimisation combinatoire, nous avons [comparé trois méthodes de recherche](https://github.com/zhihao-guo/CO_Projet_Zhihao_Xu/blob/main/solutions/results.csv) sur 36 instances en examinant à la fois le score et le temps de calcul.

[All repositories →](https://github.com/huangxu-hub?tab=repositories)
