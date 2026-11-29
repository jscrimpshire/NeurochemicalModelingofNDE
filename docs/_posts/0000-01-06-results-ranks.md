---
layout: slide
title: "Cross-Architectural Results"
---

## Cross-Architectural Results (Pairwise Mean Sim.)

| Substance | Class | TF-IDF | LSA | Word2Vec | **SBERT Rank (Sim.)** |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **LSD** | Psychedelic | 1 | 1 | 3 | **1 (0.551)** |
| ***Salvia divinorum*** | Dissociative | 5 | 4 | 1 | **2 (0.541)** |
| **DMT** | Psychedelic | 2 | 2 | 4 | **3 (0.540)** |
| **Psilocybin** | Psychedelic | 3 | 3 | 2 | **4 (0.534)** |
| **Ketamine** | Dissociative | 4 | 5 | 6 | **7 (0.480)** |
| **Cocaine** | Stimulant | 11 | 11 | 9 | **12 (0.281)** |

* **Rank Stability:** Spearman $\rho = 0.818\text{--}0.993$ ($\rho = 0.909$ between LSA & SBERT).
* **Key Shift:** Individual pairwise SBERT elevates *Salvia* (#2) & DMT (#3) above Ketamine (#7).
