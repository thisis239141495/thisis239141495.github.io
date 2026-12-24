---
layout: single
title: "Research"
permalink: /research/
author_profile: true
excerpt: "Counterfactual fairness, interpretable machine learning, and strategic decisions in competitive markets."
share: false
comments: false
related: false
---

<!-- Self-contained AcademicPages page. Edit the project text below the style block. -->
<style>
#yw-research {
  --muted:#516579; --blue:#215b87; --line:#d7e1e8;
  --teal:#14796e; --rust:#a54830; --wash:#f5f8fa;
  color:inherit; font:inherit; min-width:0;
  text-align:left; overflow-wrap:anywhere;
}
#yw-research * {box-sizing:border-box}
#yw-research :is(nav, article, section, figure, figcaption, small, button, input, label, output, details, summary, svg, text) {font-family:inherit; letter-spacing:normal}
#yw-research [hidden] {display:none!important}
#yw-research :is(section,article,h3,figure) {scroll-margin-top:6rem}
#yw-research p {margin:0 0 1.3em; font-family:inherit}
#yw-research nav {display:flex; flex-wrap:wrap; gap:.4em 1.4em; padding:.15em 0 1em; border-bottom:1px solid var(--line)}
#yw-research a {color:var(--blue); text-decoration:none; font-weight:600}
#yw-research a:hover {text-decoration:underline; text-underline-offset:3px}
#yw-research a:after {display:none}
#yw-research nav a {font-size:.86em}
#yw-research nav b {font-size:.84em; color:var(--teal); margin-right:.35em; font-variant-numeric:tabular-nums}
#yw-research article {margin:0; padding:1.55em 0 1.2em; border-bottom:1px solid var(--line)}
#yw-research h2, #yw-research h3 {padding:0; border:0; color:inherit}
#yw-research h2 {margin:0 0 .5em}
#yw-research h3 {margin:1.15em 0 .5em}
#yw-research .yw-meta {color:var(--muted); font-size:.85em; margin-bottom:1.1em}
#yw-research .yw-kicker {font-size:.72em; font-weight:700; color:var(--teal); margin:0 0 .6em}
#yw-research figure {float:none; clear:none; width:100%; display:block; padding:1.05em; background:var(--wash); border:1px solid var(--line); border-radius:10px; margin:1.1em 0; font-size:.92em; color:inherit; text-align:left}
#yw-research figcaption {display:block; width:auto; margin:0 0 .85em; font:inherit; text-align:left; font-weight:700; line-height:1.35; color:inherit}
#yw-research figcaption small {display:block; font-size:.72em; font-weight:700; color:var(--teal); margin-bottom:.4em}
#yw-research .yw-plot {display:grid; grid-template-columns:minmax(0,1.32fr) minmax(200px,1fr); align-items:center; gap:1.2em}
#yw-research svg {width:100%; height:auto; display:block; max-width:100%; overflow:visible; font-family:inherit}
#yw-research .yw-choices {display:flex; flex-wrap:wrap; gap:.4em; margin:.55em 0 .95em}
#yw-research button {appearance:none; font:inherit; line-height:1.3; font-size:.86em; font-weight:600; padding:.5em .78em; border:1px solid #bfcfda; color:var(--blue); background:#fff; border-radius:6px; cursor:pointer; min-height:36px; margin:0; text-transform:none; white-space:normal}
#yw-research button:hover {background:#e5eef5}
#yw-research button[aria-pressed="true"] {background:var(--blue); color:#fff; border-color:var(--blue)}
#yw-research :focus-visible {outline:3px solid #178579; outline-offset:3px}
#yw-research label {display:flex; align-items:baseline; justify-content:space-between; gap:.6em; font:inherit; font-size:.9em; font-weight:600; margin:0; color:inherit}
#yw-research output {font:inherit; font-variant-numeric:tabular-nums; color:var(--blue)}
#yw-research input[type=range] {display:block; width:100%; padding:0; margin:.15em 0 .5em; height:1.6em; cursor:pointer; accent-color:var(--blue); background:none; border:0; box-shadow:none}
#yw-research .yw-outcome {font-size:1.12em; font-weight:700; display:block; margin-bottom:.18em}
#yw-research .yw-small, #yw-research details {font-size:.88em; line-height:1.48; color:var(--muted)}
#yw-research figure p {margin:0; font-size:inherit; line-height:inherit}
#yw-research details {margin:.85em 0 0}
#yw-research summary {color:var(--blue); font-weight:600; cursor:pointer; line-height:1.5}
#yw-research details p {margin-top:.55em}
#yw-research .yw-key {display:flex; flex-wrap:wrap; align-items:center; gap:.35em 1.1em; font-size:.8em; color:var(--muted); margin-top:.8em}
#yw-research .yw-key span {display:inline-flex; align-items:center; gap:.4em}
#yw-research .yw-key i {display:inline-block; width:.86em; height:.86em; border-radius:2px; flex-shrink:0}
#yw-research .yw-rect {background:#e1edf7; border:1px dashed #215b87}
#yw-research .yw-rule {background:var(--teal); height:3px!important}
#yw-research .yw-witness {background:var(--rust); border-radius:50%!important}
#yw-research .yw-bars {display:grid; gap:.68em; margin:1em 0}
#yw-research .yw-label {display:flex; flex-wrap:wrap; justify-content:space-between; gap:.15em .65em; font-size:.88em; margin-bottom:.24em; font-variant-numeric:tabular-nums}
#yw-research .yw-bar {display:flex; height:.82em; background:#dfe7ee; overflow:hidden; border-radius:3px}
#yw-research .yw-bar span {display:block}
#yw-research .yw-green {background:var(--teal)}
#yw-research .yw-gray {background:#c5d1db}
#yw-research .yw-blue {background:var(--blue)}
#yw-research .yw-note {border-left:3px solid var(--teal); padding-left:.85em; font-size:.94em; margin:1em 0 .45em}
#yw-research .yw-back {display:block; font-size:.83em; margin:1em 0}
@media(max-width:780px) {
  #yw-research .yw-plot {grid-template-columns:minmax(0,1fr); gap:.65em}
  #yw-research .yw-plot svg {max-width:380px; margin:auto}
  #yw-research figure {padding:.9em; font-size:.97em}
  #yw-research nav {gap:.4em .85em}
  #yw-research button {min-height:40px}
}

#yw-research .loc-street {position:relative;height:8.1em;margin:.35em 1.1em .55em}
#yw-research .loc-axis,#yw-research .loc-span {position:absolute;left:0;right:0;top:3.2em;height:5px;background:#c9d6df;border-radius:5px}
#yw-research .loc-span {left:25%;right:25%;background:#789aa9}
#yw-research .loc-marker,#yw-research .loc-trial {position:absolute;display:grid;place-items:center;font-weight:700;transform:translateX(-50%);width:2em;height:2em;top:.25em;color:#fff;border-radius:6px}
#yw-research .loc-marker:after,#yw-research .loc-trial:after {content:"";position:absolute;height:1.2em;width:3px;background:inherit;top:95%}
#yw-research .loc-a {background:var(--teal);left:25%}
#yw-research .loc-b {background:var(--blue);left:75%}
#yw-research .loc-trial {background:#a35e14;top:4.55em}
#yw-research .loc-trial:after {top:auto;bottom:95%}
#yw-research .loc-close .loc-a {transform:translateX(-103%)}
#yw-research .loc-close .loc-b {transform:translateX(3%)}
#yw-research .loc-close .loc-a:after {right:-3%}
#yw-research .loc-close .loc-b:after {left:-3%}
#yw-research .loc-scale {position:absolute;bottom:0;left:-1em;right:-1em;display:flex;justify-content:space-between;color:var(--muted);font-size:.78em}
#yw-research .loc-metrics {display:flex;flex-wrap:wrap;gap:.5em 1em;margin:.5em 0 .85em;font-variant-numeric:tabular-nums}
#yw-research .loc-metrics div {flex:1 1 auto}
#yw-research .loc-metrics span {display:block;font-size:.8em;color:var(--muted)}
#yw-research .loc-metrics strong {font-size:1.1em}
#yw-research .loc-test {margin-top:1em;padding-top:.8em;border-top:1px solid var(--line)}
#yw-research .loc-test p {margin:.3em 0 .8em}
</style>

<div id="yw-research" markdown="0">
<nav aria-label="Research projects">
  <a href="#fairness"><b>01</b> Fairness &amp; Retraining</a>
  <a href="#interpretability"><b>02</b> Interpretable ML</a>
  <a href="#game-theory"><b>03</b> Game theory</a>
</nav>

<article id="fairness">
  <p class="yw-kicker">01 &nbsp; / &nbsp; Formal Verification & Neural Network Retraining</p>
  <h2>Causally Constrained Robustness Verification of Neural Network Fairness</h2>
  <p class="yw-meta">VeriVITA Lab, Vanderbilt University; Supervisor: Dr. Taylor T. Johnson </p>
  <p>Would a model make the same decision for the same person if a protected attribute were different? Holding every other feature fixed can miss changes that would follow from that intervention. I study how the answer depends on the causal relationships we assume and how precisely we can estimate them.</p>

  <section id="verification">
    <h3>Which predictions can we certify?</h3>
    <p>I built a verifier that uses a structural causal model to construct a set of counterfactual inputs for each person. I then use mixed-integer linear programming to check a ReLU network over that set. My verifier issues a certificate only when the prediction is stable throughout an outer bound on that set. To establish a violation, the verifier must find a counterfactual that the causal model can actually produce.</p>
    <figure id="yw-check" hidden aria-labelledby="yw-check-title">
      <figcaption id="yw-check-title"><small>Interactive illustration · synthetic model</small>When does a change in prediction count as a violation?</figcaption>
      <div class="yw-plot">
        <div>
          <svg viewBox="0 0 348 228" role="img" aria-labelledby="yw-plane-title yw-plane-description">
            <title id="yw-plane-title">Counterfactual set and classifier boundary</title>
            <desc id="yw-plane-description">The factual prediction is class zero. The green segment contains all realizable inputs. Its blue bounding box may enter class one before the segment does.</desc>
            <defs>
              <pattern id="yw-mesh" width="30" height="30" patternUnits="userSpaceOnUse" x="32" y="10"><path d="M0 30V0H30" fill="none" stroke="#dae4ec" stroke-width="1.2"/></pattern>
              <clipPath id="yw-window"><rect x="32" y="10" width="300" height="180"/></clipPath>
            </defs>
            <rect x="32" y="10" width="300" height="180" fill="#fff"/>
            <g clip-path="url(#yw-window)">
              <path id="yw-region" fill="#f7e3dc"/>
              <rect x="32" y="10" width="300" height="180" fill="url(#yw-mesh)"/>
              <rect id="yw-box" fill="#cde2f6" fill-opacity=".53" stroke="#215b87" stroke-width="1.5" stroke-dasharray="5 3"/>
              <path id="yw-boundary" fill="none" stroke="#894d40" stroke-width="2"/>
              <path id="yw-segment" fill="none" stroke="#14796e" stroke-width="4.5" stroke-linecap="round"/>
              <circle id="yw-counterexample" r="5.8" fill="#a54830" stroke="#fff" stroke-width="2"/>
            </g>
            <path d="M32 10V190H332" stroke="#7a8b99" stroke-width="1.3" fill="none"/>
            <g font-size="13" font-weight="600">
              <text x="43" y="30" fill="#4f6a80">Class 0</text>
              <text x="321" y="30" text-anchor="end" fill="#944832">Class 1</text>
            </g>
            <g fill="#516579" font-size="12.5">
              <text x="182" y="218" text-anchor="middle">Feature x</text>
              <text transform="translate(15 100) rotate(-90)" text-anchor="middle">Feature y</text>
              <text x="32" y="205" text-anchor="middle">0</text>
              <text x="332" y="205" text-anchor="middle">10</text>
              <text x="22" y="15" text-anchor="middle">6</text>
            </g>
          </svg>
          <div class="yw-key">
            <span><i class="yw-rect"></i>Outer bound</span>
            <span><i class="yw-rule"></i>Realizable inputs</span>
            <span id="yw-witness-key"><i class="yw-witness"></i>Violation</span>
          </div>
        </div>
        <div>
          <label for="yw-radius">Uncertainty radius <output id="yw-rval" for="yw-radius">1.6</output></label>
          <input type="range" id="yw-radius" min="0.1" max="3" step="0.1" value="1.6"/>
          <div class="yw-choices" role="group" aria-label="Classifier version">
            <button type="button" id="yw-before" aria-pressed="true">Original</button>
            <button type="button" id="yw-after" aria-pressed="false">Repaired</button>
          </div>
          <div aria-live="polite" aria-atomic="true">
            <strong class="yw-outcome" id="yw-verdict"></strong>
            <p class="yw-small" id="yw-reason"></p>
          </div>
        </div>
      </div>
      <details>
        <summary>How the example works</summary>
        <p>Try radii 0.5, 1.6 and 2.6 with the original model. Then switch to the repaired model at the same radius. The reference input (2, 3) is in class 0. Counterfactuals lie on the segment (5.3 + t, 3 − 0.55t) for |t| ≤ r. The box allows the two coordinates to vary independently. This conservative verifier uses only the box to issue a certificate, even when the segment would allow a tighter check. This conservative verifier uses only the box to issue a certificate, even when the segment would allow a tighter check.</p>
        <p>The classifier predicts class 1 when wx + 0.6y ≥ 8.5. Initially w = 1. The repair reduces w only as far as needed to cap the maximum score on the current box at 8.4. It recomputes the weight as the radius changes. This two-feature example illustrates a constraint on one weight. The research experiments use neural networks.</p>
      </details>
    </figure>
    <p class="yw-note"><strong>On the Bar Passage benchmark,</strong> 81.9% of the cases certified when other features were held fixed admitted a violation under our causal specification. Across five benchmarks, changing the specification could reverse conclusions in either direction.</p>
  </section>

  <section id="repair">
    <h3>From verification to model repair</h3>
    <p>Once the verifier finds a counterexample, can we correct the decision by changing only the final layer? I froze the earlier layers and expressed the verification conditions as linear constraints on the final-layer weights. This let me use linear programming to update the model while keeping its learned representation fixed.</p>
    <figure aria-labelledby="yw-accuracy-title">
      <figcaption id="yw-accuracy-title"><small>Preliminary result · synthetic data</small>Balanced accuracy at a 33.6% certification rate</figcaption>
      <div class="yw-bars">
        <div><div class="yw-label">Final-layer repair <strong>97.9%</strong></div><div class="yw-bar" aria-hidden="true"><span class="yw-green" style="width:97.9%"></span></div></div>
        <div><div class="yw-label">Threshold adjustment <strong>60.3%</strong></div><div class="yw-bar" aria-hidden="true"><span class="yw-blue" style="width:60.3%"></span></div></div>
      </div>
      <p class="yw-small">Balanced accuracy was 37.6 percentage points higher with final-layer repair. An open question is how these guarantees translate into outcomes for the people affected.</p>
    </figure>
  </section>
</article>

<article id="interpretability">
  <p class="yw-kicker">02 &nbsp; / &nbsp; Interpretable Machine Learning</p>
  <h2>When does an interpretable model fall short?</h2>
  <p class="yw-meta">Course Project for CS 6362 (Advanced Machine Learning)</p>
  <p>A simple model can outperform a more flexible one on a small, noisy sample. Would that advantage survive if we collected more data? We designed synthetic tasks to separate the error caused by interactions a model cannot express from the error caused by limited training data.</p>
  <p>A generalized additive model (GAM) gives each feature its own effect. An explainable boosting machine (EBM) can also capture pairwise interactions. We compared both with LightGBM across 21 types of data-generating processes, four noise levels and seven sample sizes.</p>
  <figure id="yw-comparison" hidden aria-labelledby="yw-comparison-title">
    <figcaption id="yw-comparison-title"><small>Experimental results · synthetic data</small>Which model had lower log loss?</figcaption>
    <div class="yw-choices" role="group" aria-label="Filter by the interactions each model can represent">
      <button type="button" data-view="all" aria-pressed="true">All settings</button>
      <button type="button" data-view="inside" aria-pressed="false">Within model capacity</button>
      <button type="button" data-view="outside" aria-pressed="false">Beyond model capacity</button>
    </div>
    <div class="yw-key">
      <span><i class="yw-green"></i>Interpretable model</span>
      <span><i class="yw-gray"></i>No clear winner</span>
      <span><i class="yw-blue"></i>LightGBM</span>
    </div>
    <div aria-live="polite" aria-atomic="true">
      <div id="yw-counts" class="yw-bars"></div>
      <p class="yw-small" id="yw-interpretation"></p>
    </div>
    <details>
      <summary>Reading the comparison</summary>
      <p>Each of the 588 settings per model combines one type of data-generating process, a noise level and a sample size. We evaluated the difference in test log loss relative to the learnable signal, using intervals over five random seeds and an equivalence band of ±0.05. The middle segment groups all settings without a clear winner.</p>
      <p>The filters apply separately to each row. Additive tasks are within capacity for both models. Pairwise tasks are within capacity for the EBM only. Three-way interactions exceed the capacity of both model specifications. The counts describe this experimental grid, so they depend on which tasks we included.</p>
    </details>
  </figure>
  <p class="yw-note"><strong>What surprised us.</strong> LightGBM tended to pull ahead sooner when the simpler model missed stronger interactions. Our theory predicted how quickly that crossover would move, but the exponent proved unstable. LightGBM’s estimation error decreased more slowly than we had assumed.</p>
</article>

<article id="game-theory">
  <p class="yw-kicker">03 &nbsp; / &nbsp; Game theory</p>
  <h2>Why do competing stores open next door?</h2>
  <p class="yw-meta">School of Mathematics, Shandong University · Advised by Dr. Jin Xu · Summer 2025</p>
  <p>Two pharmacies can share a street corner while residents at either end of the street have a long walk. Why would either pharmacy choose a location so close to its rival? This question drew me to spatial competition.</p>
  <p>During my summer research, I studied how firms choose locations and product quality when they anticipate a rival’s response. I compared quantity competition (Cournot) with price competition (Bertrand) and used Mathematica to solve a two-stage Hotelling game for subgame-perfect equilibria.</p>
  <section id="location-extension">
    <h3>What changes when stores can set prices?</h3>
    <p class="yw-meta">Independent follow-up · Interactive model · 2026</p>
    <p>To revisit the location question, I consider a street with two kinds of purchases. Some goods sell at the same fixed price in both stores. For the rest, each store chooses its own price after observing both locations. Moving closer to a rival attracts nearby buyers at the common price, but it also makes undercutting more attractive on the other purchases.</p>
    <figure id="yw-market" aria-labelledby="yw-market-title">
      <figcaption id="yw-market-title"><small>Two-stage Hotelling model · One-kilometer street</small>Where would the stores settle?</figcaption>
      <div class="loc-tools" hidden>
        <label for="yw-share">Purchases at the fixed price <output id="yw-share-n" for="yw-share">40%</output></label>
        <input id="yw-share" type="range" min="0" max="100" step="1" value="40"/>
        <div class="yw-choices" role="group" aria-label="Pricing examples">
          <button type="button" data-s="0">All flexible</button>
          <button type="button" data-s="40">40% fixed</button>
          <button type="button" data-s="50">50% fixed</button>
          <button type="button" data-s="100">All fixed</button>
        </div>
      </div>
      <div class="loc-street" role="img" id="yw-street" aria-label="Store A at 250 meters and store B at 750 meters">
        <div class="loc-axis"></div>
        <div class="loc-span" id="yw-span"></div>
        <span class="loc-marker loc-a" id="yw-pin-a">A</span>
        <span class="loc-marker loc-b" id="yw-pin-b">B</span>
        <span class="loc-trial" id="yw-pin-t" hidden>A′</span>
        <div class="loc-scale"><span>0 m</span><span>250</span><span>500</span><span>750</span><span>1,000 m</span></div>
      </div>
      <div class="loc-metrics" aria-live="polite">
        <div><span>Store locations</span><strong id="yw-sites">250 / 750 m</strong></div>
        <div><span>Separation</span><strong id="yw-gap">500 m</strong></div>
        <div><span>Mean walk</span><strong id="yw-walk">125 m</strong></div>
      </div>
      <p class="yw-small" id="yw-insight">At 40% fixed pricing, the stores sit at the quarter points. These locations minimize the average distance to the nearest store.</p>
      <div class="loc-tools loc-test" hidden>
        <strong>Could A earn more by moving?</strong>
        <p class="yw-small">Keep B in place. Move A using the slider below. Both stores reprice flexible purchases. The gold marker shows A’s trial location.</p>
        <label for="yw-move">A’s alternative location <output id="yw-move-n" for="yw-move">400 m</output></label>
        <input id="yw-move" type="range" min="0" max="1000" step="any" value="400"/>
        <div class="yw-choices">
          <button type="button" id="yw-stay">Stay at equilibrium</button>
          <button type="button" id="yw-join">Match B’s location</button>
        </div>
        <div class="yw-bars" aria-live="polite">
          <div><div class="yw-label">A’s equilibrium profit <strong id="yw-base"></strong></div><div class="yw-bar" aria-hidden="true"><span id="yw-base-bar" class="yw-green"></span></div></div>
          <div><div class="yw-label">A’s profit after moving <strong id="yw-alt"></strong></div><div class="yw-bar" aria-hidden="true"><span id="yw-alt-bar" style="background:#ac671d"></span></div></div>
        </div>
        <p id="yw-change" class="yw-small" aria-live="polite"></p>
      </div>
      <details>
        <summary>Assumptions and solution</summary>
        <p>Normalize the street to [0, 1]. Buyers are uniform in both segments, everyone buys one unit, and ties split evenly. The fixed price is 1, marginal cost is zero and travel costs equal squared distance. Locations are chosen simultaneously, followed by simultaneous pricing for the flexible segment.</p>
        <p>For distinct locations a &lt; b, let d = b − a. A buyer at x minimizes price plus travel cost. The fixed-price cutoff is (a + b)/2. With flexible prices, the cutoff shifts by (p<sub>B</sub> − p<sub>A</sub>)/(2d). Solving the two price best responses gives p<sub>A</sub> = d(2 + a + b)/3 and p<sub>B</sub> = d(4 − a − b)/3. At the same location, both flexible prices are zero.</p>
        <p>Writing s for the fixed-price fraction, the left store earns s(a + b)/2 + (1 − s)d(2 + a + b)²/18. Maximizing over locations gives a symmetric equilibrium with d = (3/2)(1 − 2s)/(1 − s), clipped to [0, 1] for s &lt; 1. If s = 1, both stores choose the midpoint. The locations are (1 − d)/2 and (1 + d)/2.</p>
        <p>The mean walk is 1,000 × [d² + (1 − d)²]/4 meters at the symmetric equilibrium. This measures physical access. The pricing subgame follows the <a href="https://felixmunozgarcia.com/wp-content/uploads/2019/09/hotelling_with_quadratic_costs-2.pdf">quadratic Hotelling model</a>. The split between fixed and flexible purchases is the extension explored here.</p>
      </details>
    </figure>
    <p class="yw-note"><strong>Same walk, opposite locations.</strong> With only flexible pricing the stores choose opposite ends. With only fixed pricing both choose the center. In either case the average customer walks 250 meters. At a 40% fixed-price share that falls to 125 meters. These thresholds depend on the model’s price and travel-cost assumptions.</p>
  </section>
</article>
<a class="yw-back" href="#yw-research">Back to projects ↑</a>
</div>

<script>
(function () {
  'use strict';
  const root = document.getElementById('yw-research');
  if (!root) return;
  const el = name => root.querySelector('#yw-' + name);
  const attrs = (node, props) => Object.keys(props).forEach(key => node.setAttribute(key, props[key]));
  const X = x => 32 + 30 * x;
  const Y = y => 190 - 30 * y;

  /* Analytic toy classifier. The box is a conservative relaxation of the line. */
  let repaired = false;
  function verify() {
    const r = Number(el('radius').value);
    const x = 5.3, y = 3, dy = 0.55 * r;
    const w = repaired ? Math.min(1, (8.4 - 0.6 * (y + dy)) / (x + r)) : 1;
    const maxBox = w * (x + r) + 0.6 * (y + dy);
    /* w stays above 0.33, so the maximum on the segment is at t = r. */
    const maxLine = w * (x + r) + 0.6 * (y - dy);
    const certified = maxBox < 8.5;
    const violation = maxLine >= 8.5;
    const line = 'M' + X((8.5 - 3.6) / w) + ' 10 L' + X(8.5 / w) + ' 190';
    attrs(el('region'), {d:line + ' L332 190 L332 10 Z'});
    attrs(el('boundary'), {d:line});
    attrs(el('box'), {x:X(x-r), y:Y(y+dy), width:60*r, height:60*dy});
    attrs(el('segment'), {d:'M' + X(x-r) + ' ' + Y(y+dy) + ' L' + X(x+r) + ' ' + Y(y-dy)});
    attrs(el('counterexample'), {cx:X(x+r), cy:Y(y-dy), visibility:violation ? 'visible' : 'hidden'});
    el('witness-key').hidden = !violation;
    el('rval').textContent = r.toFixed(1);
    el('before').setAttribute('aria-pressed', String(!repaired));
    el('after').setAttribute('aria-pressed', String(repaired));
    el('verdict').textContent = certified ? 'Certified' : violation ? 'Violation found' : 'Unknown';
    el('verdict').style.color = certified ? '#106b60' : violation ? '#a13c27' : '#86560c';
    el('reason').textContent = certified ?
      (w < 1 ? 'Reducing the weight on x to ' + w.toFixed(3) + ' keeps the entire box in class 0.' :
        'The whole box lies in class 0. Every realizable input keeps the original prediction.') :
      violation ? 'The marked point lies on the green segment in class 1. Switch to Repaired to test a weight update.' :
        'The box reaches class 1, but the green segment stays in class 0. The box alone cannot certify this case.';
  }
  el('radius').addEventListener('input', verify);
  el('before').addEventListener('click', function () { repaired = false; verify(); });
  el('after').addEventListener('click', function () { repaired = true; verify(); });
  verify();
  el('check').hidden = false;

  /* Reported counts per class: [settings, interpretable wins, LightGBM wins]. */
  const results = [
    {name:'GAM', all:[588,183,280], inside:[84,83,0]},
    {name:'EBM', all:[588,328,111], inside:[336,275,1]}
  ];
  const reading = {
    all:'The EBM won 328 of 588 comparisons. How many of those wins came from tasks whose interactions it could represent?',
    inside:'The EBM could express the interaction structure in 336 settings. It won 275 of those comparisons and lost just one. The GAM could fully represent only the additive settings.',
    outside:'Even when the interactions exceeded their capacity, the GAM won 100 comparisons and the EBM won 53. A simpler model could still have an advantage with limited, noisy data.'
  };
  const controls = el('comparison').querySelectorAll('button[data-view]');
  function compare(view) {
    controls.forEach(button => button.setAttribute('aria-pressed', String(button.dataset.view === view)));
    const chart = el('counts');
    chart.textContent = '';
    results.forEach(row => {
      const [total, wins, losses] = view === 'outside' ?
        row.all.map((value, i) => value - row.inside[i]) : row[view];
      const counts = [wins, total-wins-losses, losses];
      const item = document.createElement('div');
      const label = document.createElement('div');
      label.className = 'yw-label';
      const name = document.createElement('strong');
      name.textContent = row.name + ' · ' + total + ' settings';
      const value = document.createElement('span');
      value.textContent = wins + ' wins · ' + counts[1] + ' unclear · ' + losses + ' losses';
      label.append(name, value);
      const bar = document.createElement('div');
      bar.className = 'yw-bar';
      bar.setAttribute('aria-hidden', 'true');
      counts.forEach((count, i) => {
        const part = document.createElement('span');
        part.className = ['yw-green', 'yw-gray', 'yw-blue'][i];
        part.style.width = (100 * count / total) + '%';
        bar.appendChild(part);
      });
      item.append(label, bar);
      chart.appendChild(item);
    });
    el('interpretation').textContent = reading[view];
  }
  controls.forEach(button => button.addEventListener('click', () => compare(button.dataset.view)));
  compare('all');
  el('comparison').hidden = false;

  /* Normalize locations and recompute the pricing subgame after every move. */
  const loc = el('market');
  const pct = x => Number((100*x).toFixed(3)) + '%';
  const meters = x => Number((x*1000).toFixed(1)).toLocaleString('en-US') + ' m';
  function profitA(x, b, s) {
    if (Math.abs(x-b) < 1e-12) return s/2;
    const left = x < b;
    const mid = (x+b)/2;
    const u = left ? 1+mid : 2-mid;
    return s*(left ? mid : 1-mid) + (1-s)*Math.abs(x-b)*2*u*u/9;
  }
  function sites(s) {
    const d = s >= 0.5 ? 0 : Math.min(1, 1.5*(1-2*s)/(1-s));
    return [(1-d)/2,(1+d)/2];
  }
  function market() {
    const s = Number(el('share').value)/100;
    const [a,b] = sites(s);
    const d = b-a;
    const x = Number(el('move').value)/1000;
    const base = profitA(a,b,s), alt = profitA(x,b,s);
    const loss = Math.max(0,base-alt);
    el('share-n').textContent = Math.round(s*100)+'%';
    el('move-n').textContent = meters(x);
    el('pin-a').style.left = pct(a);
    el('pin-b').style.left = pct(b);
    el('pin-t').style.left = pct(x);
    el('pin-t').hidden = false;
    el('span').style.left = pct(a);
    el('span').style.right = pct(1-b);
    el('street').classList.toggle('loc-close',d<0.145);
    el('street').setAttribute('aria-label','A at '+meters(a)+', B at '+meters(b)+', trial A at '+meters(x));
    el('sites').textContent = meters(a).slice(0,-2)+' / '+meters(b);
    el('gap').textContent = meters(d);
    el('walk').textContent = meters((d*d+(1-d)*(1-d))/4);
    el('insight').textContent = d === 1 ? 'Separation softens price competition. Both stores prefer the ends of the street.' :
      d === 0 ? 'At least half the purchases have a common price. Moving away from the center now gives up too many of those buyers.' :
      s === 0.4 ? 'At 40% fixed pricing, the stores sit at the quarter points. These locations minimize the average distance to the nearest store.' :
      'Both incentives matter. More fixed-price purchases draw each store closer to the center.';
    el('base').textContent = base.toFixed(4);
    el('alt').textContent = alt.toFixed(4);
    el('base-bar').style.width = pct(base/0.5);
    el('alt-bar').style.width = pct(alt/0.5);
    const mid = (x+b)/2;
    const fixed = Math.abs(x-b)<1e-12 ? 0.5 : (x<b ? mid : 1-mid);
    const flex = (1+fixed)/3;
    const percent = v => (100*v).toFixed(1)+'%';
    const price = 2*Math.abs(x-b)*flex;
    const parts = [];
    if (s>0) parts.push('A’s share of fixed-price sales goes from 50% to '+percent(fixed)+'.');
    if (s<1) parts.push('A’s share of flexible-price sales goes from 50% to '+percent(flex)+'. A’s flexible price goes from '+d.toFixed(4)+' to '+price.toFixed(4)+'.');
    parts.push(loss < 1e-10 ? 'Profit is unchanged.' : (loss < .00005 ? 'Profit falls by less than 0.0001.' : 'Profit falls by '+loss.toFixed(4)+'.'));
    el('change').textContent = parts.join(' ');
    loc.querySelectorAll('button[data-s]').forEach(btn=>btn.setAttribute('aria-pressed',String(Number(btn.dataset.s)===Math.round(s*100))));
  }
  function changeShare() {
    const s = Number(el('share').value)/100;
    const a = sites(s)[0];
    el('move').value = String(Math.round(1000*(a<.35 ? a+.15 : a-.15)));
    market();
  }
  el('share').addEventListener('input', changeShare);
  el('move').addEventListener('input', market);
  el('stay').addEventListener('click', function(){el('move').value=String(1000*sites(Number(el('share').value)/100)[0]);market();});
  el('join').addEventListener('click', function(){el('move').value=String(1000*sites(Number(el('share').value)/100)[1]);market();});
  loc.querySelectorAll('button[data-s]').forEach(btn=>btn.addEventListener('click',function(){el('share').value=btn.dataset.s; changeShare();}));
  market();
  loc.querySelectorAll('.loc-tools').forEach(part=>{part.hidden=false;});
}());
</script>
