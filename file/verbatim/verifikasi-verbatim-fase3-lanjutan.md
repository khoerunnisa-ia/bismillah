# Verifikasi Kutipan Langsung (Verbatim) — Fase 3 Lanjutan (Bab 2: Sub-bab 2.5–2.7 & 2.10)

Dokumen ini mencatat kutipan langsung (*verbatim*) dari sumber primer di notebook sebelum digunakan pada revisi **Bab 2 Sub-bab 2.5, 2.6, 2.7, dan 2.10** (`bab2-fase3-lanjutan-2-5-sd-2-7-dan-2-10-v2-final.tex`).

---

## 1. Sumber untuk Sub-bab 2.5 (Korpus & Sintesis Bukti)
- **Hofer et al. (2024) — *Construction of Knowledge Graphs: Current State and Challenges*:**
  > *"Knowledge graphs generally integrate heterogeneous data from a variety of sources with unstructured and semi-structured data of different modalities (e.g., pictures, audio, text) as well as structured data such as databases or other KGs in a semantically rich way."*
  > *"Building a Knowledge Graph (KG) involves meticulous planning and strategic decision-making when selecting and integrating data sources."*
- **Aromataris et al. (2024) — *JBI Manual for Evidence Synthesis* *(Status: Terbatas `403`)*:**
  - Sesuai `pelacakan-sumber-terbatas.md`, hanya cakupan umum manual (panduan metodologis perencanaan, pencarian literatur, ekstraksi data, dan pelaporan sintesis bukti ilmiah termasuk *scoping review*) yang terkonfirmasi.

## 2. Sumber untuk Sub-bab 2.6 (Knowledge Graph)
- **Hogan et al. (2022) — *Knowledge Graphs* (`arXiv:2003.02320`):**
  > *"In this paper we provide a comprehensive introduction to knowledge graphs, which have recently garnered significant attention from both industry and academia in scenarios that require exploiting diverse, dynamic, large-scale collections of data. ... We discuss the roles of schema, identity, and context in knowledge graphs."*
- **Hofer et al. (2024):**
  > *"We, therefore, define KGs more inclusively as a graph of data consisting of semantically described entities and relations of different types that are integrated from different sources. Entities have unique identifiers. KG entities and relations can be semantically described by an ontology."*
  > *"A KG’s ontology defines the concepts, relationships, and rules governing the semantic structure within a KG of one or several domains that also include the types and properties of entities and their relationships."*
  > *"Moreover, for each fact (entity, relation, property) in the KG, there can be metadata such as about provenance, i.e., information about the origin of data artifacts. Such fact-level provenance is sometimes called deep or statement-level provenance."*
- **Xu et al. (2023) — *Knowledge graph and CBR-based approach*:**
  > *"Ontologies provide a generalized data model that captures shared properties and relationships among general types of things, and don't include information about specific individuals within a particular domain. By utilizing ontologies as a framework, specific case information can be added to create a knowledge graph."*
  > *"The construction of the BOAKG involves two types of knowledge triples: <entity, link, entity> and <entity, attribute, attribute value>. All bridge accident cases are stored in the form of triples in a Neo4j database, which is achieved through an automatic Python script."*
- **Zhang & Soh (2024) — *EDC*:**
  > *"To address these problems, we propose a three-phase framework named Extract-Define-Canonicalize (EDC): open information extraction followed by schema definition and post-hoc canonicalization."*

## 3. Sumber untuk Sub-bab 2.7 (GraphRAG & Dual-Path Retrieval — Tanpa Peng et al.)
- **Lewis et al. (2020) — *RAG*:**
  > *"We explore a general-purpose fine-tuning recipe for retrieval-augmented generation (RAG) -- models which combine pre-trained parametric and non-parametric memory for language generation."*
- **Osipjan et al. (2025) — *GraphTrace*:**
  > *"Despite these advancements, conventional RAG methods often lack the capacity for structured reasoning or sensemaking, as they typically retrieve from unstructured sources without semantic or relational context [8]. Recent work has explored the use of knowledge graphs (KGs) in RAG systems, referred to as GraphRAG, combining the retrieval power of RAG with the semantic structure of KGs."*
- **Chen et al. (2024) — *BGE-M3*:**
  > *"It provides a uniform support for the semantic retrieval of more than 100 working languages. It can simultaneously accomplish the three common retrieval functionalities: dense retrieval, multi-vector retrieval, and sparse retrieval."*
- **Zhang et al. (2026) — *MultiGraph-Vet*:**
  > *"Although retrieval-augmented generation can ground LLM outputs in external knowledge sources, dense vector retrieval alone may remain sensitive to surface-level lexical overlap."*
  > *"The BGE-M3 model (Chen et al., 2024) was employed to encode each symptom phrase S_i into a 1024-dimensional dense vector v_i belonging to the real coordinate space R^1024. ... Once vectorized, the embeddings are instantiated as native properties (symptom_embedding) within a Neo4j graph database. To accelerate high-dimensional retrieval, an HNSW (Hierarchical Navigable Small World) index was configured using cosine similarity, supporting efficient k-nearest neighbor (k-NN) queries during the diagnostic retrieval phase."*
  > *"Path B performs rule-guided hybrid matching to improve robustness when explicit symptom names, disease names, anatomical sites, or lesion cues are present in the normalized symptom set. To reduce score instability caused by missing graph attributes, we use the coalesce operator during score computation so that missing values are replaced by default zero-valued contributions."*
  > *"In our implementation, direct symptom matches and disease-name or alias matches are assigned higher priority than broader descriptive-text matches, because they provide more specific clinical evidence for candidate disease retrieval."*
- **Qu et al. (2026) — *GraphRAG-Vet*:**
  > *"By transforming the unstructured natural-language query into a structured subgraph retrieval task, we ensure strict alignment between the model’s output and verified medical facts. The system introduces a Hard Constraint Injection Mechanism that acts as a 'clinical guardrail,' forcing the model to reject queries when evidence is insufficient, thereby achieving a near-zero hallucination rate."*

## 4. Sumber Tambahan untuk Sub-bab 2.10 (Penelitian Terdahulu)
- **Ahsan et al. (2023):**
  > *"Pada penelitian ini akan menggunakan teknologi untuk melakukan proses klasifikasi terhadap penyakit ayam dengan memanfaatkan model deep learning dari arsitektur Convolutional Neural Netwok (CNN), yaitu InceptionV3. Dalam melakukan proses klasifikasi penyakit ayam, menggunakan dataset citra feses ayam dengan jumlah 8067 Sehat, Salmonella, Coccidiosis, dan penyakit Newcastle. Pada proses penelitian dilakukan tiga skenario percobaan dengan menggunakan 20 epoch, 50 epoch dan 100 epoch. Dari hasil percobaan, penggunaan nilai 100 epoch menghasilkan nilai akurasi paling tinggi dengan nilai 94.05%."*
- **Guo et al. (2025) (*DOSA-YOLO*):**
  > *"This study introduces an enhanced YOLOv11 model, DOSA-YOLO, designed to detect four prevalent chicken diseases: avian pox, coccidiosis, Mycoplasma gallisepticum, and Newcastle disease. ... Experimental results demonstrated that DOSA-YOLO achieved a mean Average Precision (mAP) of 97.2% and an F1-score of 95.0%, outperforming the seven other algorithms while maintaining a balance between lightweight design and performance with GFLOPs of 6.9 and 2.87 M parameters."*
- **He et al. (2026) (*ChickVLM*):**
  > *"Built upon the Qwen2.5VL-7B architecture, ChickVLM is refined through a three-stage training pipeline encompassing continued pre-training, concept alignment, and instruction fine-tuning. To ensure high parameter efficiency suitable for agricultural electronic instrumentation, LoRA-based fine-tuning was strategically employed."*
  > Tabel 3: ChickVLM mencapai `BLEU-4: 0.532`, `ROUGE-L: 0.608`, `Accuracy: 85.3%`, dan `F1 Score: 0.827` pada dataset CMDD (9.000 pasangan dialog multimodal, 7 penyakit ayam).
- **Qu et al. (2026) (*GraphRAG-Vet*):**
  > *"First, we constructed a domain knowledge map comprising 2500 elements and 3000 relationships, covering high-frequency diseases in cows such as mastitis and ketosis. ... we fine-tuned a domain-specialized NER model based on the BERT-base-uncased encoder... GraphRAG-Vet adopts Qwen-2-7B-Chat as the base LLM for Semantic-to-Cypher translation and constrained reasoning... our model achieves 100% accuracy in 'Core Diseases' ... Even in the challenging 'Boundary Testing' subset ... the model maintains a high performance of 88%."*
- **Zhang et al. (2026) (*MultiGraph-Vet*):**
  > *"MultiGraph-Vet integrates a bovine veterinary knowledge graph, visual lesion parsing, colloquial symptom normalization, environmental context fusion, and a multimodal safety gate."*
  > Tabel 2: MultiGraph-Vet mencapai `Diagnostic Accuracy: 80.36%`, `Candidate Recall@K: 87.27%`, `Safe Interception Rate: 96.83%`, dan `Hallucination Rate: 3.35%`.
