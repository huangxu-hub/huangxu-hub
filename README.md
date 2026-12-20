<div align="center">
  <img src="assets/hero.svg" width="100%" alt="Huang Xu — AI and intelligent systems; speech, machine learning, knowledge and reasoning" />
</div>

<p align="center">
  <strong>Master 2 Computer Science · Université Paris Cité</strong><br/>
  Research interests: speech &amp; language processing, machine learning, knowledge representation and intelligent agents.
</p>

<p align="center">
  <a href="#selected-projects"><b>Projects</b></a> &nbsp;·&nbsp;
  <a href="#technical-toolbox"><b>Toolbox</b></a> &nbsp;·&nbsp;
  <a href="#research--education"><b>Research &amp; education</b></a> &nbsp;·&nbsp;
  <a href="#en-français"><b>FR</b></a>
</p>

## About me

Hi, I'm **Huang Xu (黄旭)**, a graduate computer science student in Paris. I'm interested in how AI systems turn raw information into useful, structured outputs: from speech and documents to semantic graphs and optimization problems.

My M1 research internship focused on speaker diarization, automatic transcription and collaborative LLM-assisted post-correction. In M2, I'm studying intelligent agents, computational argumentation, reinforcement learning and automated planning. I enjoy learning through experiments, understanding the limitations of models, and documenting what can be reproduced.

**Currently:** exploring research and applied AI opportunities for a Master 2 internship.

## Selected projects

<a href="https://github.com/huangxu-hub/speaker-diarization-transcription">
  <img src="assets/research.svg" width="100%" alt="Speaker diarization and transcription — research internship, Python, pyannote.audio and Whisper" />
</a>

**[Speaker diarization &amp; transcription →](https://github.com/huangxu-hub/speaker-diarization-transcription)** &nbsp; `Research internship · Phase 1` · `April–July 2026`

Speech segmentation, speaker embeddings and clustering, timestamp alignment with automatic transcription, post-processing and quality analysis. The repository includes recovered historical research scripts and a separate demonstration; confidential audio and transcripts are not included.
 
<a href="https://github.com/huangxu-hub/llm-transcript-postcorrection">
  <img src="assets/postcorrection.svg" width="100%" alt="LLM transcript post-correction — research phase 2, Streamlit, Qwen and Gemma" />
</a>

**[LLM transcript post-correction &amp; enrichment →](https://github.com/huangxu-hub/llm-transcript-postcorrection)** &nbsp; `Research internship · Phase 2` · `Collaborative`

Original post-correction application source supplied by collaborator [Zhihao Guo](https://github.com/zhihao-guo). Conservative LLM text correction, discourse enrichment, glossary and local correction memory, Streamlit human validation, segmentation editing and export. The public release excludes confidential data and credentials, and includes a synthetic example with four passing offline tests.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/huangxu-hub/box-office-prediction"><img src="assets/box-office.svg" alt="Box-office prediction | machine learning" width="100%" /></a>
<br/><b><a href="https://github.com/huangxu-hub/box-office-prediction">Box-office prediction ↗</a></b><br/>
Random forest regression from film metadata. Original group work: data cleaning, exploratory data analysis and reporting. The published implementation is a documented AI-assisted reconstruction.
</td>
<td width="50%" valign="top">
<a href="https://github.com/huangxu-hub/cinema-knowledge-graph"><img src="assets/knowledge-graph.svg" alt="Cinema knowledge graph | semantic web" width="100%" /></a>
<br/><b><a href="https://github.com/huangxu-hub/cinema-knowledge-graph">Cinema knowledge graph ↗</a></b><br/>
Collaborative M1 project: RDF/RDFS cinema ontology, structured knowledge and SPARQL queries. Original recovered source files.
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

<a href="https://github.com/zhihao-guo/CO_Projet_Zhihao_Xu">
  <img src="assets/multiday-routing.svg" width="100%" alt="Multi-day route optimization: greedy, local search and iterated local search in Java" />
</a>

**[Multi-day route optimization →](https://github.com/zhihao-guo/CO_Projet_Zhihao_Xu)** &nbsp; `M1 coursework` · `Collaborative · Original repository`

Joint project with Zhihao Guo: time-window constrained routing across multiple days with hotel continuity and score maximization. Java implementations of greedy construction, local search and iterated local search; 36 problem instances, solution files and CSV experiment results.

**Other collaborative work:** [Hackathon project](https://github.com/beieb/hackaton).

## Technical toolbox

**Programming &amp; workflow**

<img src="assets/badge-0.svg" alt="Python" /> <img src="assets/badge-1.svg" alt="Java" /> <img src="assets/badge-2.svg" alt="Git" /> <img src="assets/badge-3.svg" alt="Jupyter" />

**Data &amp; machine learning**

<img src="assets/badge-4.svg" alt="NumPy" /> <img src="assets/badge-5.svg" alt="pandas" /> <img src="assets/badge-6.svg" alt="scikit-learn" />

**Speech &amp; knowledge representation**

<img src="assets/badge-7.svg" alt="pyannote.audio" /> <img src="assets/badge-8.svg" alt="Whisper" /> <img src="assets/badge-streamlit.svg" alt="Streamlit" /> <img src="assets/badge-9.svg" alt="RDF / RDFS" /> <img src="assets/badge-10.svg" alt="SPARQL" />

| Area | Methods and concepts |
| --- | --- |
| Speech processing | VAD, speaker segmentation, embeddings, clustering, diarization evaluation (DER/JER), ASR |
| Machine learning | data preparation, exploratory analysis, regression, random forests, cross-validation principles, MAE/RMSE/R² |
| Language models &amp; human review | prompt design, structured model output, conservative correction guards, Streamlit, transcript enrichment |
| Knowledge &amp; retrieval | RDF, RDFS, OWL concepts, SPARQL, vector similarity, RAG |
| Optimization &amp; agents | CVRP heuristics, greedy construction, local search, iterated local search, constraint modeling, reinforcement learning, multi-agent systems, argumentation, automated planning |

The toolbox combines techniques from my research and coursework. The optional components and experimental limitations of each public implementation are described in its repository.

## Research &amp; education

| Period | Institution &amp; focus |
| --- | --- |
| 2026–present | **Université Paris Cité** — Master 2 Informatique; intelligent agents, argumentation, learning and automated planning |
| Apr–Jul 2026 | **Université de Tours / LIFAT & Usetech’Lab** — M1 research internship; diarization, transcription and LLM-assisted post-correction |
| 2025–2026 | **Université de Tours** — Master 1 Informatique, ISA; AI, semantic web, data storage and combinatorial optimization |

## En français

Étudiante en **Master 2 Informatique à l’Université Paris Cité**, après un Master 1 à l’Université de Tours. Je m’intéresse au traitement automatique de la parole, à l’apprentissage automatique, aux graphes de connaissances, à l’optimisation et aux systèmes multi-agents.

Mon stage de M1 comporte deux phases complémentaires : diarisation/transcription et post-correction collaborative par LLM. Mes dépôts présentent notamment des scripts de recherche retrouvés, des travaux académiques collaboratifs et des prototypes de révision documentés. Les sources historiques, les reconstructions récentes et les contributions de groupe sont distinguées dans les README.

---

<p align="center">
  <sub>Research · code · experiments — <a href="https://github.com/huangxu-hub?tab=repositories">explore all repositories</a></sub>
</p>
