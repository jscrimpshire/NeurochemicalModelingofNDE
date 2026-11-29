---
layout: slide
title: "Cross-Architectural Rank Stability"
---

<div style="display: flex; align-items: center; justify-content: space-between; gap: 20px; font-size: 0.72em;">
  <div style="flex: 1.2;">
    <table>
      <thead>
        <tr>
          <th>Substance</th>
          <th>TF-IDF</th>
          <th>LSA</th>
          <th>W2V</th>
          <th>SBERT (Sim.)</th>
        </tr>
      </thead>
      <tbody>
        <tr><td><strong>LSD</strong></td><td>1</td><td>1</td><td>3</td><td><strong>1 (0.551)</strong></td></tr>
        <tr><td><strong><em>Salvia divinorum</em></strong></td><td>5</td><td>4</td><td>1</td><td><strong>2 (0.541)</strong></td></tr>
        <tr><td><strong>DMT</strong></td><td>2</td><td>2</td><td>4</td><td><strong>3 (0.540)</strong></td></tr>
        <tr><td><strong>Psilocybin</strong></td><td>3</td><td>3</td><td>2</td><td><strong>4 (0.534)</strong></td></tr>
        <tr><td><strong>Ketamine</strong></td><td>4</td><td>5</td><td>6</td><td><strong>7 (0.480)</strong></td></tr>
        <tr><td><strong>Cocaine</strong></td><td>11</td><td>11</td><td>9</td><td><strong>12 (0.281)</strong></td></tr>
      </tbody>
    </table>
    <p style="text-align: left; margin-top: 12px;">Pairwise SBERT elevates <em>Salvia</em> (#2) &amp; DMT (#3) while shifting Ketamine to #7.</p>
  </div>
  <div style="flex: 0.9;">
    <img src="{{ site.baseurl }}/assets/final_spearman_heatmap.png" alt="Spearman Heatmap" style="max-height: 360px; margin: 0;">
    <p style="font-size: 0.9em; margin-top: 6px;">Spearman &rho; = 0.818–0.993 across architectures</p>
  </div>
</div>
