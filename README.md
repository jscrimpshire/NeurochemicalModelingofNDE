# Neurochemical Modeling of Near-Death Experiences via Cross-Architectural Semantic Similarity

**Author:** Jackson Scrimpshire (`jscrimpshire@tulane.edu`)  
**Course:** CMPS 6730 — Natural Language Processing (Tulane University)

## Overview & Goals
Near-death experiences (NDEs) exhibit consistent subjective features—out-of-body perception, light/void imagery, ego dissolution, and mystical unity—that closely resemble altered states induced by endogenous NMDA receptor antagonists (e.g., ketamine) or serotonergic $5\text{-HT}_{2\text{A}}$ agonists (e.g., DMT, LSD). Prior computational work relied exclusively on bag-of-words Latent Semantic Analysis (LSA) and single-centroid averages. This project evaluates whether compound proximity rankings remain invariant across modern neural representations and whether distinct **individual NDE subtypes** align with specific pharmacological classes.

## Methods
* **Corpus ($N = 617$):** 80 questionnaire-stripped NDE narratives from NDERF (`nderf.org`) and 537 mono-substance trip reports across 12 compounds from Erowid (`LeData/erowid-experiences`), cleansed with a 45-term regex leakage mask.
* **Four Representation Architectures:** Sparse TF-IDF (unigrams/bigrams), Truncated-SVD LSA ($k=100$), IDF-weighted GloVe/Word2Vec (300d), and chunked Sentence-BERT (`all-mpnet-base-v2`, 220-word sliding windows).
* **Individual-Level Analysis & Validation:** Computed the full $80 \times 537$ pairwise cosine similarity matrix, clustered NDEs into $K=3$ phenomenological subtypes via $K$-means, and validated findings using 5-fold CV drug-class classification, 10,000-iteration permutation tests, and TF-IDF product lexical driver attribution.

## Key Conclusions
* **Cross-Architectural Stability:** Compound rankings correlate strongly across all four architectures (Spearman $\rho = 0.818\text{--}0.993$), with classical psychedelics and dissociatives outranking stimulant/depressant controls ($\Delta = +0.1489$, $p = 5.88 \times 10^{-73}$).
* **Individual Subtype Alignment:** Unsupervised $K$-means clustering separates NDEs into **Mystical/Transcendent ($n=51$)**, **Shared-Death/Familial ($n=9$)**, and **Clinical Resuscitation ($n=20$)** subtypes. **DMT** ranks #1 for mystical NDEs ($0.562$), whereas bystander shared-death narratives drop sharply across all compounds.

![2D UMAP Semantic Projection](docs/assets/final_umap_projection.png)
