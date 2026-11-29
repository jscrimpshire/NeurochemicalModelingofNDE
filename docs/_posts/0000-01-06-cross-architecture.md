---
layout: slide
title: "Cross-Architectural Agreement"
---

<div style="display: flex; align-items: center; justify-content: space-between; gap: 24px; font-size: 0.80em;">
  <div style="flex: 1.05; text-align: left; line-height: 1.45;">
    <ul>
      <li><strong>Positive Control (Within-Erowid 5-Fold CV):</strong> All four models sort the 5 drug classes well above the 20% random baseline (LSA: 76.9%, TF-IDF: 75.0%, SBERT: 64.8%, Word2Vec: 59.2%).</li>
      <li><strong>High Rank Consistency:</strong> Drug rankings agree strongly across all four models (Spearman &rho; = 0.818 to 0.993; &rho; = 0.909 between LSA and SBERT).</li>
      <li><strong>Takeaway:</strong> The overall drug hierarchy is stable across text architectures, not an artifact of one model.</li>
    </ul>
  </div>
  <div style="flex: 0.95; text-align: center;">
    <img src="{{ site.baseurl }}/assets/final_spearman_heatmap.png" alt="Spearman Heatmap" style="max-height: 390px; margin: 0;">
    <p style="font-size: 0.85em; margin-top: 8px;"><strong>Figure 1: Pairwise Spearman rank correlations across models.</strong></p>
  </div>
</div>
