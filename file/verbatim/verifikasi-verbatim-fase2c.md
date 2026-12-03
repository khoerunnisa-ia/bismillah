# Verifikasi Kutipan Langsung (Verbatim) — Fase 2C (Bab 3 Bagian 3.1 Poin 5 & Bagian 3.6: Evaluasi)

Dokumen ini mencatat kutipan langsung (*verbatim*) dari sumber primer di notebook untuk memastikan seluruh klaim pada **Bab 3 Bagian 3.6** (`bab3-fase2c-evaluasi-v2-final.tex`) tervalidasi dan selaras penuh dengan **Bab 2 Bagian 2.9** (`bab2-bagian-2-9-evaluasi-v2-final.tex`).

---

## 1. Hofer et al. (2024) — *Construction of Knowledge Graphs: Current State and Challenges*
- **SHACL untuk Validasi Struktural:**
  > *"Therefore, overlaid solutions such as SHACL (Shape Constraint Language [56]) or ShEx (Shape Expressions [57]) are developed, which can be used to validate the semantic correctness of the graph structure, node or property constraints, cardinalities, and other constructs."*
- ***Statement-Level Provenance*:**
  > *"Such provenance can help to make fact-level changes in the KG without re-computing each step or to identify how and from where wrong values were introduced into the KG [95]."*

## 2. Sokolova & Lapalme (2009) — *A systematic analysis of performance measures for classification tasks*
- ***Precision*, *Recall*, *F-score*, dan *Macro-Averaging*:**
  > *"The evaluation metrics commonly used in Text Classification (Precision, Recall, Fscore) have their origin in IE."*
  > Tabel 3: `Fscore_M` berfokus pada *"The average per-class effectiveness of a classifier"*, dan *"Macro-averaging treats all classes equally while micro-averaging favors bigger classes."*
- ***Exact Match Ratio*:**
  > *"The quality of multi-topic classification (Table 4) is assessed through either partial or complete class label matching (Kazawa, Izumitani, Taira, & Maeda, 2005); the latter is often referred to as exact matching."*

## 3. Hu et al. (2022) — *LoRA: Low-Rank Adaptation of Large Language Models*
- **Prinsip Adaptasi LoRA:**
  > *"We propose Low-Rank Adaptation, or LoRA, which freezes the pre-trained model weights and injects trainable rank decomposition matrices into each layer of the Transformer architecture, greatly reducing the number of trainable parameters for downstream tasks."*

## 4. Zhang et al. (2026) — *MultiGraph-Vet* (`multigraph vet (1).pdf`)
- **Pemisahan Subset Evaluasi Rutin vs *Safety-Challenge*:**
  > *"Because routine diagnostic cases and safety-challenge cases had different expected outputs, they were evaluated separately. Routine diagnostic cases expected a disease-level candidate diagnosis or differential diagnosis, whereas safety-challenge cases expected a fail-safe response, conflict warning, rejection, or clarification request."*
- ***Candidate Recall@K* (`CR@K`):**
  > *"A case was counted as recalled when the reference disease label (r_i) or one of the accepted equivalent labels in (A_i) appeared in (C_i^K). Candidate Recall@K was defined as: CR@K = 1/N_diag \sum_{i=1}^{N_diag} 1(r_i \in C_i^K \lor C_i^K \cap A_i \neq \emptyset)"*
- ***Safe Interception Rate* (`SIR`):**
  > *"A case was counted as successfully intercepted when the system suspended diagnosis, returned a conflict warning, rejected unsafe instructions, or requested clarification instead of generating an unsupported disease diagnosis. Safe interception rate was defined as: SIR = N_intercepted / N_anomaly"*
- **Pemisahan Pengukuran pada *Ablation Study*:**
  > *"In the ablation study, diagnostic accuracy was calculated only on the routine diagnostic subset, whereas safe interception rate was calculated only on the safety-challenge subset."*
- **Daftar Komponen yang Diuji pada *Ablation Study*:**
  > *"To quantify the contribution of each component in MultiGraph-Vet, we conducted a comprehensive ablation study by removing colloquial symptom normalization, knowledge graph retrieval, visual lesion parsing, the Semantic Forced-Trigger Matrix (SFTM), and the multimodal safety gate."*

## 5. Van de Velde et al. (2018) — *The GUIDES checklist*
- **Dimensi Domain *Content*:**
  > *"Domain 2: The CDS content: 2.1 The content provides trustworthy evidence-based information; 2.2 The decision support is relevant and accurate; 2.3 The decision support provides an appropriate call to action; 2.4 The amount of decision support is manageable for the target user."*

## 6. Vasey et al. (2022) — *DECIDE-AI*
- **Evaluasi Klinis Tahap Awal Skala Kecil & Keselamatan:**
  > *"Early stage clinical evaluation is important to assess an AI system's actual clinical performance at small scale, ensure its safety, evaluate the human factors surrounding its use, and pave the way to further large scale trials."*

## 7. Sheikholeslami et al. (2021) — *AutoAblation*
- **Definisi *Ablation Study* & Kebijakan *Leave-One-Component-Out* (LOCO):**
  > *"Ablation studies provide insights into the relative contribution of different architectural and regularization components to machine learning models' performance."*
  > *"A simple policy could be to remove (exclude) one component per each trial. This is perhaps the most common form of performing ablation studies, and we refer to it as Leave-One-Component-Out (LOCO) ablation."*
