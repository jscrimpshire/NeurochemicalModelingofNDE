---
layout: slide
title: "Substance Rankings & Statistical Significance"
---

<div style="display: flex; align-items: center; justify-content: space-between; gap: 24px; font-size: 0.74em;">
  <div style="flex: 1.15;">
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
        <tr><td>LSD</td><td>1</td><td>1</td><td>3</td><td>1 (0.551)</td></tr>
        <tr><td><em>Salvia divinorum</em></td><td>5</td><td>4</td><td>1</td><td>2 (0.541)</td></tr>
        <tr><td>DMT</td><td>2</td><td>2</td><td>4</td><td>3 (0.540)</td></tr>
        <tr><td>Psilocybin</td><td>3</td><td>3</td><td>2</td><td>4 (0.534)</td></tr>
        <tr><td>Ketamine</td><td>4</td><td>5</td><td>6</td><td>7 (0.480)</td></tr>
        <tr><td>Cocaine</td><td>11</td><td>11</td><td>9</td><td>12 (0.281)</td></tr>
      </tbody>
    </table>
  </div>
  <div style="flex: 0.95; text-align: left; line-height: 1.45;">
    <ul>
      <li><strong>Top Compounds:</strong> LSD, <em>Salvia divinorum</em>, DMT, and psilocybin lead across every architecture, while ketamine drops to #7 under Sentence-BERT.</li>
      <li><strong>Group Gap:</strong> Psychedelics and dissociatives (&mu; = 0.5209) score much higher than stimulants and depressants (&mu; = 0.3720), a +0.1489 difference.</li>
      <li><strong>Statistical Significance:</strong> Mann–Whitney <em>U</em> <em>p</em> = 5.88 &times; 10<sup>&minus;73</sup>; 10,000-shuffle permutation test <em>p</em> = 0.00010.</li>
    </ul>
  </div>
</div>
