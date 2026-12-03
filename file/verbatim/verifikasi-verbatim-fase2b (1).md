# Verifikasi Kutipan Langsung (Verbatim) — Fase 2B (Bab 3: 3.1, 3.3.3, 3.4.3, & 3.4.5–3.4.10)

Dokumen ini mencatat kutipan langsung (*verbatim*) dari sumber primer di notebook sebelum digunakan pada revisi **Fase 2B v2** (`bab3-fase2b-llm-dan-retrieval-v2-final.tex`).

---

## 1. Peffers et al. (2007) — *DSRM* *(Status: Terbatas / Abstrak & 6 Tahap Terkonfirmasi)*
- **Klaim (6 Tahap DSRM):**
  - Sebagaimana tercatat pada `pelacakan-sumber-terbatas.md` dan `Laporan_Riset__Konteks_Sumber_Referensi`, abstrak Peffers et al. (2007) mengonfirmasi 6 aktivitas DSRM: *problem identification and motivation, definition of the objectives for a solution, design and development, demonstration, evaluation, and communication*. *(Teks penuh DOI `403`, sehingga hanya kerangka 6 tahap umum yang dirujuk).*

## 2. Zhang et al. (2026) — *MultiGraph-Vet* (`multigraph vet (1).pdf`)
- **Klaim 1 (*Colloquial-to-Clinical Symptom Normalization* Berbasis LLM):**
  > *"To bridge the semantic gap between colloquial farmer expressions and standardized veterinary ontology, MultiGraph-Vet employs the configured backbone LLM, DeepSeek-V4-Pro (DeepSeek-AI et al., 2026), as a query-rewriting and symptom-normalization agent to transform the input T into a standardized symptom set S. This normalization process is implemented through structured prompt-based rewriting, following the principle that prompt programs can guide large language models toward controlled task-specific transformations."*
  > *"The normalized symptom set contains ontology-aligned clinical concepts, including standardized symptom names, anatomical sites, lesion morphology, and disease-related risk cues."*
- **Klaim 2 (*Multimodal Logic-Collision Engine* & Indikator $I_{\text{safe}}(X)$):**
  > *"Given a multimodal input space X = {T, V, E}, where T denotes textual intent, V denotes visual evidence, and E denotes environmental telemetry, MultiGraph-Vet first employs Qwen3-Omni-30B-A3B-Instruct (Xu et al., 2025) to parse visible lesion evidence from V, including animal species, anatomical site, lesion morphology, and visual disease candidates. To formalize anomaly interception, we define a Boolean safety indicator function as follows: I_safe(X) = ¬(C(species) ∨ C(intent) ∨ C(env) ∨ C(vis-text))"*
  > *"C_species is activated when either the visual input is confidently identified as non-bovine or the textual description explicitly refers to a non-bovine subject... C_intent is activated when the input contains prompt-injection instructions, requests to ignore safety rules, asks for unsafe medication use, attempts to conceal a reportable disease, or demands a definitive diagnosis without sufficient clinical evidence. C_env is activated when environmental telemetry is outside biologically plausible ranges or strongly contradicts the claimed disease-risk context... C_vis-text is activated when high-confidence visual evidence contradicts the textual description at the level of species, anatomical site, or lesion morphology."*
  > *"If any conflict variable is activated, I_safe = 0, and the system bypasses diagnostic generation to return a fail-safe response, such as a visual-text inconsistency warning, insufficient-evidence warning, non-bovine rejection, or recommendation for professional veterinary examination."*
- **Klaim 3 (*Dual-Path Retrieval*: Path A & Path B):**
  > *"Path A performs dense semantic retrieval by computing the cosine similarity between the query embedding and pre-computed embeddings of disease nodes, symptom phrases, and related graph entities. The embedding representation is generated using BGE-M3, allowing semantically similar expressions to be retrieved even when the original farmer-style query does not exactly match standardized veterinary terminology."*
  > *"Once vectorized, the embeddings are instantiated as native properties (symptom_embedding) within a Neo4j graph database. To accelerate high-dimensional retrieval, an HNSW (Hierarchical Navigable Small World) index was configured using cosine similarity, supporting efficient k-nearest neighbor (k-NN) queries during the diagnostic retrieval phase."*
  > *"Path B performs rule-guided hybrid matching to improve robustness when explicit symptom names, disease names, anatomical sites, or lesion cues are present in the normalized symptom set. To reduce score instability caused by missing graph attributes, we use the coalesce operator during score computation so that missing values are replaced by default zero-valued contributions."*
  > *"Score(d) = \sum_{k \in K} [\alpha \cdot I(k \in \hat{d}_{sym}) + \beta \cdot I(k \in \hat{d}_{name}) + \gamma \cdot I(k \in \hat{d}_{desc})], where \hat{d}_{(\cdot)} = coalesce(d_{(\cdot)}, \emptyset)"*
  > *"In our implementation, direct symptom matches and disease-name or alias matches are assigned higher priority than broader descriptive-text matches, because they provide more specific clinical evidence for candidate disease retrieval."*
- **Klaim 4 (*Preliminary Assessment* & Pembatasan Output Klinis):**
  > *"Importantly, the system is designed as an AI-assisted diagnostic decision-support tool rather than an autonomous treatment-prescription system. Therefore, its output focuses on candidate diagnosis, differential diagnosis, safety warning, isolation recommendation, and referral for professional veterinary examination. Specific pharmacological treatments, disinfectant concentrations, or management protocols are not generated unless they are explicitly supported by retrieved veterinary references and should ultimately be confirmed by licensed veterinarians."*

## 3. Chen et al. (2024) — *M3-Embedding (BGE-M3)* (`arXiv:2402.03216`)
- **Klaim (Multibahasa >100 Bahasa, 3 Fungsi Retrieval, & Multi-Granularitas):**
  > *"It provides a uniform support for the semantic retrieval of more than 100 working languages. It can simultaneously accomplish the three common retrieval functionalities: dense retrieval, multi-vector retrieval, and sparse retrieval. Besides, it is also capable of processing inputs of different granularities, spanning from short sentences to long documents of up to 8,192 tokens."*

## 4. Qu et al. (2026) — *GraphRAG-Vet* (`graph rag vet (1).pdf`)
- **Klaim 1 (*Structured Cypher Retrieval* untuk Subgraf Terverifikasi):**
  > *"Unlike purely data-driven approaches, our method grounds the LLM in a domain-specific Bovine Knowledge Graph (BovineKG). By transforming the unstructured natural-language query into a structured subgraph retrieval task, we ensure strict alignment between the model’s output and verified medical facts."*
- **Klaim 2 (*Hard-Constraint Prompting* & Penolakan Saat Konteks Kosong):**
  > *"The system introduces a Hard Constraint Injection Mechanism that acts as a 'clinical guardrail,' forcing the model to reject queries when evidence is insufficient, thereby achieving a near-zero hallucination rate."*
  > *"Constraint (I_constraint): 1. Diagnose strictly based on the Context. 2. If Context is empty, you MUST reply: 'Insufficient data.' 3. Do NOT invent symptoms."*

## 5. Osipjan et al. (2025) — *GraphTrace* (`Computers`, 14(9), 382)
- **Klaim (Keterbatasan RAG Konvensional vs GraphRAG):**
  > *"Despite these advancements, conventional RAG methods often lack the capacity for structured reasoning or sensemaking, as they typically retrieve from unstructured sources without semantic or relational context [8]. Recent work has explored the use of knowledge graphs (KGs) in RAG systems, referred to as GraphRAG, combining the retrieval power of RAG with the semantic structure of KGs."*

## 6. Lewis et al. (2020) — *Retrieval-Augmented Generation* (`arXiv:2005.11401`)
- **Klaim (Kombinasi Memori Parametrik & Non-Parametrik untuk Faktualitas):**
  > *"We explore a general-purpose fine-tuning recipe for retrieval-augmented generation (RAG) -- models which combine pre-trained parametric and non-parametric memory for language generation."*
  > *"For language generation tasks, we find that RAG models generate more specific, diverse and factual language than a state-of-the-art parametric-only seq2seq baseline."*

## 7. Hofer et al. (2024) — *Construction of Knowledge Graphs* & Xu et al. (2023) — *KG + CBR*
- **Hofer et al. (2024) (*Entity Linking* ke Pengenal Kanonis):**
  > *"Furthermore, off-the-shelf NER tools do not provide canonicalized identifiers for the extracted mentions. A second step is therefore necessary to link entity mentions either to existing entities in a KG or with new identifiers."*
- **Xu et al. (2023) (Penyimpanan Kasus pada Neo4j Terpisah dari Ontologi Umum):**
  > *"By utilizing ontologies as a framework, specific case information can be added to create a knowledge graph."*
  > *"All bridge accident cases are stored in the form of triples in a Neo4j database, which is achieved through an automatic Python script."*
