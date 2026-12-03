# Verifikasi Kutipan Langsung (Verbatim) — Fase 2A (Bab 3: 3.3.2, 3.4.1, 3.4.2, 3.4.4)

Dokumen ini mencatat kutipan langsung (*verbatim*) dari sumber primer di notebook sebelum digunakan pada revisi **Fase 2A** (`bab3-fase2a-revisi-sitasi-v2-final.tex`).

---

## 1. Pulik et al. (2026) — *Scoping review on the prioritisation of high-consequence infectious pathogens*
- **Klaim (Langkah & 5 Tema Kriteria Prioritisasi Patogen):**
  > *"While a diversity of processes and methods of analysis exist, there were common practices and steps, notably identifying candidate priority pathogens and developing assessment criteria, and then scoring the former against the latter to reach a final priority list. There were commonalities in the criteria themes used to score pathogens, such as severity of disease, transmissibility, prevalence, impact and mitigation measures."*

## 2. Liu et al. (2025) — *Review of respiratory syndromes in poultry*
- **Klaim (Patogen Pernapasan Unggas & Kompleksitas Infeksi):**
  > *"Respiratory syndromes (RS) include a variety of diseases that lead to respiratory dysfunction, resulting in significant economic losses for the poultry industry. Infectious agents and unfavourable environmental factors cause these respiratory diseases, and rapid transmission, high morbidity rates, and frequent mixed infections characterise them."*
  > *"This review article examines the common sources of respiratory infections in poultry flocks, including infectious bronchitis virus, avian influenza virus, Newcastle disease virus, infectious laryngotracheitis virus, avian metapneumovirus, pathogenic Escherichia coli, Haemophilus paragallinarum, Mycoplasma gallisepticum, and Chlamydia."*

## 3. Xu et al. (2023) — *Knowledge graph and CBR-based approach*
- **Klaim 1 (Pemisahan Ontologi/Model Umum dan Kasus Spesifik):**
  > *"Ontologies provide a generalized data model that captures shared properties and relationships among general types of things, and don't include information about specific individuals within a particular domain. By utilizing ontologies as a framework, specific case information can be added to create a knowledge graph."*
- **Klaim 2 (Representasi Triple di Neo4j):**
  > *"The construction of the BOAKG involves two types of knowledge triples: <entity, link, entity> and <entity, attribute, attribute value>. All bridge accident cases are stored in the form of triples in a Neo4j database, which is achieved through an automatic Python script."*

## 4. Zhang & Soh (2024) — *Extract, Define, Canonicalize (EDC)*
- **Klaim (Pemisahan Ekstraksi, Definisi Skema, dan Kanonisasi Berbasis LLM):**
  > *"To address these problems, we propose a three-phase framework named Extract-Define-Canonicalize (EDC): open information extraction followed by schema definition and post-hoc canonicalization."*

## 5. Hofer et al. (2024) — *Construction of Knowledge Graphs: Current State and Challenges*
- **Klaim 1 (Peran Ontologi dalam Struktur Semantik KG):**
  > *"A KG’s ontology defines the concepts, relationships, and rules governing the semantic structure within a KG of one or several domains that also include the types and properties of entities and their relationships."*
- **Klaim 2 (Tahapan *Knowledge Extraction*: NER, *Entity Linking*, & *Relation Extraction*):**
  > *"The main steps of text-based knowledge representation are named-entity recognition, entity linking, and relation extraction."*
  > *"Furthermore, off-the-shelf NER tools do not provide canonicalized identifiers for the extracted mentions. A second step is therefore necessary to link entity mentions either to existing entities in a KG or with new identifiers."*
- **Klaim 3 (*Statement-Level Provenance*):**
  > *"Moreover, for each fact (entity, relation, property) in the KG, there can be metadata such as about provenance, i.e., information about the origin of data artifacts. Such fact-level provenance is sometimes called deep or statement-level provenance. ... Such provenance can help to make fact-level changes in the KG without re-computing each step or to identify how and from where wrong values were introduced into the KG."*
- **Klaim 4 (Validasi Struktural SHACL):**
  > *"Therefore, overlaid solutions such as SHACL (Shape Constraint Language [56]) or ShEx (Shape Expressions [57]) are developed, which can be used to validate the semantic correctness of the graph structure, node or property constraints, cardinalities, and other constructs."*

## 6. Hu et al. (2022) — *LoRA: Low-Rank Adaptation of Large Language Models*
- **Klaim (Pembekuan Bobot & Matriks Dekomposisi *Low-Rank*):**
  > *"We propose Low-Rank Adaptation, or LoRA, which freezes the pre-trained model weights and injects trainable rank decomposition matrices into each layer of the Transformer architecture, greatly reducing the number of trainable parameters for downstream tasks."*

## 7. Sokolova & Lapalme (2009) — *A systematic analysis of performance measures for classification tasks*
- **Klaim 1 (*Precision*, *Macro-F1*):**
  > *"The evaluation metrics commonly used in Text Classification (Precision, Recall, Fscore) have their origin in IE."*
  > Tabel 3: `Fscore_M` berfokus pada *"The average per-class effectiveness of a classifier"*, dan *"Macro-averaging treats all classes equally while micro-averaging favors bigger classes."*
- **Klaim 2 (*Exact Match Ratio*):**
  > *"The quality of multi-topic classification (Table 4) is assessed through either partial or complete class label matching (Kazawa, Izumitani, Taira, & Maeda, 2005); the latter is often referred to as exact matching."*

## 8. Vasey et al. (2022) — *DECIDE-AI*
- **Klaim (Evaluasi Klinis Tahap Awal Skala Kecil):**
  > *"Early stage clinical evaluation is important to assess an AI system's actual clinical performance at small scale, ensure its safety, evaluate the human factors surrounding its use, and pave the way to further large scale trials."*

---

## Catatan Kejujuran Akses Sumber Terbatas (`pelacakan-sumber-terbatas.md`)
- **Ceva Poultry Indonesia:** URL induk di `sumber.txt` terblokir; angka rekap `495 dari 1.037 laporan (47,73%)` merujuk pada hasil rekapitulasi peneliti di `bab2.pdf` (`2.1.2`) dan belum dapat diverifikasi dari tautan langsung.
- **WOAH, FAO, & Merck Veterinary Manual:** Di `sumber.txt` hanya tercantum sebagai rujukan portal umum (bahkan `FAO` belum tercantum di `sumber.txt`). Jika nama organisasi tersebut tetap disebut di `3.3.2`, jangan memaksakan sitasi angka spesifik darinya; cukup sebut sebagai rujukan standar penyakit pernapasan unggas secara umum atau pastikan dokumennya dilampirkan jika mengutip angka.
