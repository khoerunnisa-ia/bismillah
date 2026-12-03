# Verifikasi Kutipan Langsung (Verbatim) — Fase 3 Bagian Awal (Bab 2: Sub-bab 2.1 s/d 2.4)

Dokumen ini mencatat kutipan langsung (*verbatim*) dari sumber primer di notebook sebelum digunakan pada revisi **Bab 2 Sub-bab 2.1 s/d 2.4** (`bab2-fase3-awal-2-1-sd-2-4-v2-final.tex`).

---

## 1. Chapot et al. (2024) — *Needs and capabilities for improving poultry production and health management in Indonesia*
- **Konteks Peternakan Ayam Petelur & Biosekuriti di Indonesia:**
  > *"the poultry sector still involves a large number of small and medium enterprises operating in low biosecurity settings, which creates risks for disease emergence and spread."*
  > *"High-impact endemic diseases such as Newcastle disease (ND) and highly pathogenic avian influenza (HPAI) continue to cause major economic losses."*
  > *"Focusing primarily on the layer sector allowed us to fill an important research gap, as most past studies have been conducted in the broiler sector."*
- **Kebutuhan Informasi & Sistem Data Terintegrasi:**
  > *"Second, integrated and real-time data and surveillance systems would enable early warning and facilitate rapid decision-making in response to new opportunities and challenges. Definition of industry-level data standards would also be beneficial to ensure the interoperability and reliability of data across sectors."*

## 2. Liu et al. (2025) — *Review of respiratory syndromes in poultry*
- **Karakteristik Penyakit Pernapasan Unggas & Patogen Utama:**
  > *"Respiratory syndromes (RS) include a variety of diseases that lead to respiratory dysfunction, resulting in significant economic losses for the poultry industry. Infectious agents and unfavourable environmental factors cause these respiratory diseases, and rapid transmission, high morbidity rates, and frequent mixed infections characterise them."*
  > *"Current vaccines often do not provide effective prevention, and the overuse of certain medications can lead to increased bacterial resistance, complicating prevention and control efforts."*
  > *"This review article examines the common sources of respiratory infections in poultry flocks, including infectious bronchitis virus, avian influenza virus, Newcastle disease virus, infectious laryngotracheitis virus, avian metapneumovirus, pathogenic Escherichia coli, Haemophilus paragallinarum, Mycoplasma gallisepticum, and Chlamydia. It also considers non-infectious factors such as adverse environmental conditions and management errors."*

## 3. Guo et al. (2025) — *DOSA-YOLO: Detection of Common Chicken Diseases Using Phenotypic Features*
- **Pemanfaatan Fitur Fenotipik Eksternal:**
  > *"These images were categorized based on phenotypic features such as comb, eyes, and wattles, as well as pathological anatomical characteristics."*
  > *"Through analysis of key phenotypic features including comb, eyes, wattles, and neck, the model accurately identifies avian pox, coccidiosis, Mycoplasma gallisepticum, Newcastle disease and healthy status..."*

## 4. Suranta et al. (2024) & Veliyanti & Sasmoko (2024) — *Sistem Pakar Forward Chaining*
- **Suranta et al. (2024):**
  > *"Dalam penelitian ini dibangun sebuah sistem dengan menerapkan metode Forward Chaining untuk mendapatkan hasil yang paling dekat dengan gejala dari penyakit yang menyerang hewan tersebut."*
- **Veliyanti & Sasmoko (2024):**
  > *"the use of android technology with the forward chaining method can be done in the disease identification process in laying hens. This is to prevent the spread of the disease by early identification of sick chickens."*

## 5. Yang et al. (2025) — *MMCD (Multimodal Chicken-feces Diagnosis)*
- **Komplementaritas Citra & Teks dalam Diagnosis Penyakit Ayam:**
  > *"Conventional visual-only methods face limitations due to environmental sensitivity and high visual similarity among feces from different diseases. To address this, we propose MMCD (Multimodal Chicken-feces Diagnosis), a ResNet50-based multimodal fusion model leveraging semantic complementarity between images and descriptive text to enhance diagnostic precision."*
  > *"Experiments demonstrate that MMCD significantly outperforms single-modal baselines in Accuracy (+8.69%), Recall (+8.72%), Precision (+8.67%), and F1 score (+8.72%)."*

## 6. Liang et al. (2026) — *A Comprehensive Survey and Guide to MLLMs*
- **Definisi Multimodalitas pada MLLM:**
  > *"Unlike unimodal models restricted to a single input type, MLLMs process multiple modalities simultaneously, providing a more comprehensive understanding that reflects real-world interactions."*
- **Tiga Komponen Arsitektur VLM:**
  > *"At its core, a vision–language MLLM usually follows an encoder–connector–language-model pipeline. A visual encoder extracts image or video features, a connector module projects those features into a representation compatible with the language model, and the language model backbone generates task-appropriate text, labels, or actions conditioned on both modalities."*
- ***Fine-Tuning* & LoRA pada VLM:**
  > *"Techniques such as instruction tuning and parameter-efficient methods (e.g., multiway adapters, LoRA) have been developed to reduce the computational cost of fine-tuning and improve adaptability across diverse tasks."*

## 7. Hu et al. (2022) — *LoRA* & He et al. (2026) — *ChickVLM*
- **Hu et al. (2022):**
  > *"We propose Low-Rank Adaptation, or LoRA, which freezes the pre-trained model weights and injects trainable rank decomposition matrices into each layer of the Transformer architecture, greatly reducing the number of trainable parameters for downstream tasks."*
- **He et al. (2026) (*ChickVLM*):**
  > *"To enable efficient specialization, we integrate Low-Rank Adaptation (LoRA) into selected transformer blocks of the language model, preserving the majority of pretrained weights to reduce computational cost."*

## 8. Zhang & Soh (2024), Lewis et al. (2020), Osipjan et al. (2025), & Zhang et al. (2026)
- **Zhang & Soh (2024) (*EDC*):**
  > *"To address these problems, we propose a three-phase framework named Extract-Define-Canonicalize (EDC): open information extraction followed by schema definition and post-hoc canonicalization."*
- **Lewis et al. (2020) (*RAG*):**
  > *"For language generation tasks, we find that RAG models generate more specific, diverse and factual language than a state-of-the-art parametric-only seq2seq baseline."*
- **Osipjan et al. (2025) (*GraphTrace*):**
  > *"Recent work has explored the use of knowledge graphs (KGs) in RAG systems, referred to as GraphRAG, combining the retrieval power of RAG with the semantic structure of KGs."*
- **Zhang et al. (2026) (*MultiGraph-Vet*):**
  > *"Rapid and reliable disease assessment is essential for dairy cow health management, but field-level clinical inputs are often colloquial, noisy, visually ambiguous, and context-dependent."*
  > *"MultiGraph-Vet integrates a bovine veterinary knowledge graph, visual lesion parsing, colloquial symptom normalization, environmental context fusion, and a multimodal safety gate."*
  > *"MultiGraph-Vet is intended to support preliminary assessment and risk-aware decision-making rather than replace professional veterinary diagnosis."*
