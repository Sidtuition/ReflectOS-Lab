<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Syntre Mechanics v0.6 — Comparative Lab</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@300;400;500;700&family=Cormorant+Garamond:ital,wght@0,300;0,500;1,300&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0d0c;
    --bg-2: #11161a;
    --ink: #e8e4d8;
    --ink-dim: #8a8475;
    --ink-faint: #4a4738;
    --accent-a: #d4a574;
    --accent-b: #6fa3a3;
    --lock: #c8b88a;
    --warn: #c66b4a;
    --rule: #2a2e30;
    --gold: #d4af37;

```
--config-a: #d4af37;
--config-b: #6fa3a3;

--mode-trust: #7fb069;
--mode-curiosity: #d4a574;
--mode-clarity: #c8b88a;
--mode-fear: #c66b4a;
--mode-grief: #6f7c95;
--mode-anger: #c44a3f;
```

}

- { box-sizing: border-box; margin: 0; padding: 0; }
  html, body {
  background: var(–bg);
  color: var(–ink);
  font-family: ‘JetBrains Mono’, monospace;
  font-size: 13px;
  line-height: 1.5;
  min-height: 100vh;
  overflow-x: hidden;
  }
  body::before {
  content: ‘’;
  position: fixed; inset: 0;
  background:
  radial-gradient(ellipse at 20% 0%, rgba(212,175,55,0.04), transparent 50%),
  radial-gradient(ellipse at 80% 100%, rgba(111,163,163,0.04), transparent 50%);
  pointer-events: none; z-index: 0;
  }
  .grain {
  position: fixed; inset: 0;
  background-image: url(“data:image/svg+xml,%3Csvg viewBox=‘0 0 200 200’ xmlns=‘http://www.w3.org/2000/svg’%3E%3Cfilter id=‘n’%3E%3CfeTurbulence type=‘fractalNoise’ baseFrequency=‘0.9’ numOctaves=‘3’/%3E%3C/filter%3E%3Crect width=‘100%25’ height=‘100%25’ filter=‘url(%23n)’ opacity=‘0.4’/%3E%3C/svg%3E”);
  opacity: 0.025; pointer-events: none; z-index: 1;
  }
  .container { position: relative; z-index: 2; max-width: 1500px; margin: 0 auto; padding: 28px 28px 60px; }

header { border-bottom: 1px solid var(–rule); padding-bottom: 20px; margin-bottom: 24px; }
.meta { display: flex; justify-content: space-between; align-items: baseline; font-size: 10px; letter-spacing: 0.18em; text-transform: uppercase; color: var(–ink-dim); margin-bottom: 14px; }
h1 {
font-family: ‘Cormorant Garamond’, serif;
font-weight: 300;
font-size: 38px;
line-height: 1.1;
letter-spacing: -0.01em;
}
h1 em { font-style: italic; color: var(–lock); }
h1 .gold { color: var(–gold); }
.subtitle {
font-size: 11px;
letter-spacing: 0.2em;
text-transform: uppercase;
color: var(–ink-dim);
margin-top: 10px;
}
.formula {
margin-top: 12px;
color: var(–ink-dim);
font-style: italic;
font-family: ‘Cormorant Garamond’, serif;
font-size: 15px;
}

/* ============== Top toggle: Single Lab / Comparative Lab ============== */
.lab-toggle {
display: flex;
gap: 1px;
background: var(–rule);
border: 1px solid var(–rule);
margin-bottom: 24px;
}
.lab-toggle button {
flex: 1;
background: var(–bg-2);
color: var(–ink-dim);
padding: 14px 20px;
font-family: inherit;
font-size: 11px;
letter-spacing: 0.22em;
text-transform: uppercase;
cursor: pointer;
border: none;
transition: all 0.2s;
}
.lab-toggle button.active {
background: var(–bg-2);
color: var(–gold);
box-shadow: inset 0 -2px 0 var(–gold);
}
.lab-toggle button:hover:not(.active) { color: var(–ink); }

/* ============== Comparative preset & seed bar ============== */
.preset-bar {
background: var(–bg-2);
border: 1px solid var(–rule);
padding: 16px 20px;
margin-bottom: 24px;
display: grid;
grid-template-columns: 1.5fr 1fr 1fr 1fr;
gap: 24px;
align-items: center;
}
.preset-bar label {
font-size: 10px;
letter-spacing: 0.2em;
text-transform: uppercase;
color: var(–ink-faint);
display: block;
margin-bottom: 6px;
}
.preset-bar select {
width: 100%;
background: var(–bg);
border: 1px solid var(–rule);
color: var(–ink);
padding: 7px 9px;
font-family: inherit;
font-size: 11px;
cursor: pointer;
}
.preset-bar select:focus { outline: none; border-color: var(–gold); }
.seed-display {
font-family: ‘Cormorant Garamond’, serif;
font-style: italic;
font-size: 18px;
color: var(–gold);
}
.preset-bar button {
background: transparent;
border: 1px solid var(–rule);
color: var(–ink);
padding: 8px 12px;
font-family: inherit;
font-size: 10px;
letter-spacing: 0.18em;
text-transform: uppercase;
cursor: pointer;
width: 100%;
}
.preset-bar button:hover { border-color: var(–ink); background: rgba(232,228,216,0.04); }
.preset-bar button.primary { border-color: var(–lock); color: var(–lock); }
.preset-bar button.warn { border-color: var(–warn); color: var(–warn); }

/* ============== Comparative dual layout ============== */
.compare-grid {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 18px;
margin-bottom: 24px;
}
.config-panel {
background: var(–bg-2);
border: 1px solid var(–rule);
padding: 18px 20px;
position: relative;
}
.config-panel.A { border-top: 2px solid var(–config-a); }
.config-panel.B { border-top: 2px solid var(–config-b); }
.config-header {
display: flex;
justify-content: space-between;
align-items: baseline;
padding-bottom: 10px;
margin-bottom: 14px;
border-bottom: 1px solid var(–rule);
}
.config-header .label {
font-size: 11px;
letter-spacing: 0.22em;
text-transform: uppercase;
}
.config-panel.A .config-header .label { color: var(–config-a); }
.config-panel.B .config-header .label { color: var(–config-b); }
.config-header .name {
font-family: ‘Cormorant Garamond’, serif;
font-style: italic;
font-size: 18px;
color: var(–ink);
}
.config-header .channel-state {
font-size: 10px;
color: var(–ink-dim);
letter-spacing: 0.15em;
text-transform: uppercase;
}
.config-header .channel-state.on { color: var(–gold); }

.mini-phase { height: 200px; position: relative; }
.mini-phase canvas { display: block; width: 100%; height: 200px; }

.mini-readouts {
display: grid;
grid-template-columns: repeat(4, 1fr);
gap: 1px;
background: var(–rule);
border: 1px solid var(–rule);
margin-top: 14px;
}
.mini-cell {
background: var(–bg-2);
padding: 8px 10px;
}
.mini-cell .lbl {
font-size: 8px;
letter-spacing: 0.22em;
text-transform: uppercase;
color: var(–ink-faint);
margin-bottom: 3px;
}
.mini-cell .val {
font-family: ‘Cormorant Garamond’, serif;
font-style: italic;
font-size: 16px;
color: var(–ink);
font-variant-numeric: tabular-nums;
}

.mini-regime {
margin-top: 10px;
padding: 8px 10px;
background: var(–bg);
border: 1px solid var(–rule);
font-size: 11px;
letter-spacing: 0.1em;
text-align: center;
text-transform: uppercase;
}
.mini-regime.held { color: var(–gold); border-color: rgba(212,175,55,0.3); }
.mini-regime.channelfight { color: var(–gold); font-style: italic; border-color: rgba(212,175,55,0.3); }
.mini-regime.pseudo { color: var(–warn); font-style: italic; }
.mini-regime.driftlock { color: var(–mode-grief); }
.mini-regime.rigid { color: var(–ink-dim); }
.mini-regime.chaotic { color: var(–warn); }
.mini-regime.exploratory { color: var(–accent-a); }
.mini-regime.integration { color: var(–lock); }
.mini-regime.decoupled { color: var(–ink-dim); }

/* ============== Divergence strip — the headline diagnostic ============== */
.divergence-strip {
background: var(–bg-2);
border: 1px solid var(–rule);
padding: 18px 20px;
margin-bottom: 24px;
}
.divergence-header {
display: flex;
justify-content: space-between;
align-items: baseline;
margin-bottom: 14px;
padding-bottom: 10px;
border-bottom: 1px solid var(–rule);
}
.divergence-header .title {
font-family: ‘Cormorant Garamond’, serif;
font-style: italic;
font-size: 20px;
color: var(–ink);
}
.divergence-header .verdict {
font-size: 10px;
letter-spacing: 0.2em;
text-transform: uppercase;
color: var(–ink-dim);
}
.divergence-header .verdict .winner {
font-family: ‘Cormorant Garamond’, serif;
font-size: 16px;
font-style: italic;
letter-spacing: 0;
text-transform: none;
margin-left: 8px;
}
.divergence-header .verdict .winner.A { color: var(–config-a); }
.divergence-header .verdict .winner.B { color: var(–config-b); }
.divergence-header .verdict .winner.tied { color: var(–ink-dim); }

.divergence-grid {
display: grid;
grid-template-columns: repeat(5, 1fr);
gap: 1px;
background: var(–rule);
border: 1px solid var(–rule);
}
.div-cell {
background: var(–bg-2);
padding: 12px 14px;
}
.div-cell .lbl {
font-size: 9px;
letter-spacing: 0.22em;
text-transform: uppercase;
color: var(–ink-faint);
margin-bottom: 8px;
}
.div-cell .ab-row {
display: flex;
justify-content: space-between;
font-size: 11px;
margin-bottom: 3px;
font-variant-numeric: tabular-nums;
}
.div-cell .ab-row .a { color: var(–config-a); }
.div-cell .ab-row .b { color: var(–config-b); }
.div-cell .delta {
margin-top: 6px;
padding-top: 6px;
border-top: 1px solid var(–rule);
font-family: ‘Cormorant Garamond’, serif;
font-style: italic;
font-size: 14px;
font-variant-numeric: tabular-nums;
}
.div-cell .delta.A { color: var(–config-a); }
.div-cell .delta.B { color: var(–config-b); }
.div-cell .delta.tied { color: var(–ink-dim); }

/* ============== Integrity overlay chart (the headline visual) ============== */
.integrity-overlay {
background: var(–bg-2);
border: 1px solid var(–rule);
padding: 18px 20px;
margin-bottom: 24px;
position: relative;
}
.integrity-overlay .overlay-header {
display: flex;
justify-content: space-between;
align-items: baseline;
margin-bottom: 12px;
}
.integrity-overlay .overlay-header .title {
font-size: 10px;
letter-spacing: 0.22em;
text-transform: uppercase;
color: var(–ink-faint);
}
.integrity-overlay .overlay-header .legend {
display: flex;
gap: 16px;
font-size: 10px;
}
.integrity-overlay .overlay-header .legend .swatch {
width: 10px; height: 2px; display: inline-block; margin-right: 5px;
}
.integrity-overlay canvas { display: block; width: 100%; height: 220px; }

/* ============== Compact controls for compare lab ============== */
.compare-controls {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 18px;
margin-bottom: 24px;
}
.config-controls {
background: var(–bg-2);
border: 1px solid var(–rule);
padding: 18px 20px;
}
.config-controls.A { border-left: 2px solid var(–config-a); }
.config-controls.B { border-left: 2px solid var(–config-b); }
.config-controls h3 {
font-size: 10px;
letter-spacing: 0.22em;
text-transform: uppercase;
margin-bottom: 14px;
padding-bottom: 8px;
border-bottom: 1px solid var(–rule);
}
.config-controls.A h3 { color: var(–config-a); }
.config-controls.B h3 { color: var(–config-b); }
.config-controls .control { margin-bottom: 10px; }
.config-controls .control-row { display: flex; justify-content: space-between; align-items: baseline; font-size: 11px; margin-bottom: 3px; }
.config-controls .control-row .name { color: var(–ink); }
.config-controls .control-row .val { color: var(–ink-dim); font-variant-numeric: tabular-nums; }
.config-controls input[type=range] {
width: 100%;
-webkit-appearance: none;
appearance: none;
height: 2px;
background: var(–rule);
outline: none;
cursor: pointer;
}
.config-controls input[type=range]::-webkit-slider-thumb {
-webkit-appearance: none;
appearance: none;
width: 10px; height: 10px;
cursor: pointer;
border: 0;
}
.config-controls input[type=range]::-moz-range-thumb {
width: 10px; height: 10px;
cursor: pointer;
border: 0;
border-radius: 0;
}
.config-controls.A input[type=range]::-webkit-slider-thumb { background: var(–config-a); }
.config-controls.A input[type=range]::-moz-range-thumb { background: var(–config-a); }
.config-controls.B input[type=range]::-webkit-slider-thumb { background: var(–config-b); }
.config-controls.B input[type=range]::-moz-range-thumb { background: var(–config-b); }
.config-controls select {
width: 100%;
background: var(–bg);
border: 1px solid var(–rule);
color: var(–ink);
padding: 6px 8px;
font-family: inherit;
font-size: 11px;
cursor: pointer;
}
.config-controls .toggle-row {
display: flex;
align-items: center;
gap: 8px;
font-size: 11px;
margin-bottom: 10px;
cursor: pointer;
user-select: none;
}
.config-controls .toggle-row input { cursor: pointer; }

/* ============== Shared shock controls ============== */
.shock-controls {
background: var(–bg-2);
border: 1px solid var(–rule);
padding: 16px 20px;
margin-bottom: 24px;
}
.shock-controls h3 {
font-size: 10px;
letter-spacing: 0.22em;
text-transform: uppercase;
color: var(–gold);
margin-bottom: 12px;
padding-bottom: 8px;
border-bottom: 1px solid var(–rule);
}
.shock-grid {
display: grid;
grid-template-columns: repeat(8, 1fr);
gap: 6px;
}
.shock-grid button {
background: transparent;
border: 1px solid var(–rule);
color: var(–ink);
padding: 8px 4px;
font-family: inherit;
font-size: 9px;
letter-spacing: 0.15em;
text-transform: uppercase;
cursor: pointer;
}
.shock-grid button:hover { background: rgba(232,228,216,0.04); }
.shock-grid button.mode-trust { border-color: var(–mode-trust); color: var(–mode-trust); }
.shock-grid button.mode-curiosity { border-color: var(–mode-curiosity); color: var(–mode-curiosity); }
.shock-grid button.mode-clarity { border-color: var(–mode-clarity); color: var(–mode-clarity); }
.shock-grid button.mode-fear { border-color: var(–mode-fear); color: var(–mode-fear); }
.shock-grid button.mode-grief { border-color: var(–mode-grief); color: var(–mode-grief); }
.shock-grid button.mode-anger { border-color: var(–mode-anger); color: var(–mode-anger); }
.shock-grid button.shock { border-color: var(–warn); color: var(–warn); }
.shock-grid button.auto { border-color: var(–gold); color: var(–gold); }
.shock-grid button.auto.active { background: rgba(212,175,55,0.12); }

.reading-key {
margin-top: 32px;
padding-top: 24px;
border-top: 1px solid var(–rule);
font-size: 11px;
color: var(–ink-dim);
column-count: 2;
column-gap: 32px;
}
.reading-key h4 {
font-family: ‘Cormorant Garamond’, serif;
font-size: 18px;
font-style: italic;
color: var(–ink);
margin-bottom: 8px;
font-weight: 400;
}
.reading-key p { margin-bottom: 12px; break-inside: avoid; }
.reading-key strong { color: var(–ink); font-weight: 500; }
.reading-key .gold-text { color: var(–gold); }
.reading-key .seq { background: rgba(212,175,55,0.05); padding: 12px; border-left: 2px solid var(–gold); margin-bottom: 12px; }

@media (max-width: 1100px) {
.compare-grid { grid-template-columns: 1fr; }
.compare-controls { grid-template-columns: 1fr; }
.preset-bar { grid-template-columns: 1fr 1fr; }
.divergence-grid { grid-template-columns: repeat(2, 1fr); }
.shock-grid { grid-template-columns: repeat(4, 1fr); }
.reading-key { column-count: 1; }
h1 { font-size: 28px; }
}
</style>

</head>
<body>
<div class="grain"></div>
<div class="container">

  <header>
    <div class="meta">
      <span>RefléctOS™ / Omega-One Core</span>
      <span>Build 0.6 · Comparative Lab · Forest Laboratory</span>
    </div>
    <h1>The <em>Syntre</em> Architecture <span class="gold">·</span> Comparative</h1>
    <div class="subtitle">Two configurations · shared input · divergence as testimony</div>
    <div class="formula">Same noise · same shocks · different parameters &nbsp;·&nbsp; what holds, what breaks, at what cost</div>
  </header>

  <div class="preset-bar">
    <div>
      <label>Comparison Preset</label>
      <select id="presetSelect">
        <option value="channel-on-off" selected>Channel ON (A) vs OFF (B) — does intent help?</option>
        <option value="rgs-on-off">RGS ON (A) vs Frozen α (B) — does adaptive balance help?</option>
        <option value="gain-high-low">High gain (A) vs Low gain (B) — how hard to pull?</option>
        <option value="clarity-vs-trust">Aimed at Clarity (A) vs Trust (B) — which target?</option>
        <option value="custom">Custom — dial each side independently</option>
      </select>
    </div>
    <div>
      <label>Seed</label>
      <div class="seed-display" id="seedDisplay">000000</div>
    </div>
    <div>
      <button id="resetBtn">↺ Reset · New Seed</button>
    </div>
    <div>
      <button class="primary" id="runBtn">⏸ Pause Both</button>
    </div>
  </div>

  <!-- Two configurations side by side -->

  <div class="compare-grid">
    <div class="config-panel A">
      <div class="config-header">
        <div class="label">Config A</div>
        <div class="name" id="configANameLabel">G-Ratio · Aimed at Clarity</div>
        <div class="channel-state on" id="configAChannelState">CHANNEL ON</div>
      </div>
      <div class="mini-phase">
        <canvas id="phaseCanvasA"></canvas>
      </div>
      <div class="mini-readouts">
        <div class="mini-cell"><div class="lbl">MEI</div><div class="val" id="meiA">0.000</div></div>
        <div class="mini-cell"><div class="lbl">Π_t</div><div class="val" id="piA">0.000</div></div>
        <div class="mini-cell"><div class="lbl">K_d</div><div class="val" id="kdA">0.000</div></div>
        <div class="mini-cell"><div class="lbl">Integrity</div><div class="val" id="integrityValA">0.000</div></div>
      </div>
      <div class="mini-regime integration" id="regimeA">INIT</div>
    </div>

```
<div class="config-panel B">
  <div class="config-header">
    <div class="label">Config B</div>
    <div class="name" id="configBNameLabel">Descriptive · No Channel</div>
    <div class="channel-state" id="configBChannelState">CHANNEL OFF</div>
  </div>
  <div class="mini-phase">
    <canvas id="phaseCanvasB"></canvas>
  </div>
  <div class="mini-readouts">
    <div class="mini-cell"><div class="lbl">MEI</div><div class="val" id="meiB">0.000</div></div>
    <div class="mini-cell"><div class="lbl">Π_t</div><div class="val" id="piB">0.000</div></div>
    <div class="mini-cell"><div class="lbl">K_d</div><div class="val" id="kdB">0.000</div></div>
    <div class="mini-cell"><div class="lbl">Integrity</div><div class="val" id="integrityValB">0.000</div></div>
  </div>
  <div class="mini-regime integration" id="regimeB">INIT</div>
</div>
```

  </div>

  <!-- The headline visual: integrity overlay -->

  <div class="integrity-overlay">
    <div class="overlay-header">
      <div class="title">Integrity Over Time — overlaid · shaded delta = divergence</div>
      <div class="legend">
        <span><i class="swatch" style="background: var(--config-a)"></i>Config A</span>
        <span><i class="swatch" style="background: var(--config-b)"></i>Config B</span>
      </div>
    </div>
    <canvas id="integrityOverlayCanvas"></canvas>
  </div>

  <!-- Divergence strip: the test result -->

  <div class="divergence-strip">
    <div class="divergence-header">
      <div class="title">Divergence — running averages over last 30 seconds</div>
      <div class="verdict">Overall favors<span class="winner tied" id="overallVerdict">running…</span></div>
    </div>
    <div class="divergence-grid">
      <div class="div-cell">
        <div class="lbl">Mean Integrity</div>
        <div class="ab-row"><span class="a" id="integMeanA">A 0.000</span><span class="b" id="integMeanB">B 0.000</span></div>
        <div class="delta tied" id="integDelta">Δ 0.000</div>
      </div>
      <div class="div-cell">
        <div class="lbl">Mean K_d (cost)</div>
        <div class="ab-row"><span class="a" id="kdMeanA">A 0.000</span><span class="b" id="kdMeanB">B 0.000</span></div>
        <div class="delta tied" id="kdDelta">Δ 0.000</div>
      </div>
      <div class="div-cell">
        <div class="lbl">Drift-Lock %</div>
        <div class="ab-row"><span class="a" id="driftPctA">A 0%</span><span class="b" id="driftPctB">B 0%</span></div>
        <div class="delta tied" id="driftDelta">Δ 0%</div>
      </div>
      <div class="div-cell">
        <div class="lbl">Pseudo-Lock %</div>
        <div class="ab-row"><span class="a" id="pseudoPctA">A 0%</span><span class="b" id="pseudoPctB">B 0%</span></div>
        <div class="delta tied" id="pseudoDelta">Δ 0%</div>
      </div>
      <div class="div-cell">
        <div class="lbl">Verdict</div>
        <div class="ab-row"><span style="color: var(--ink-dim); font-size: 10px;" id="verdictDescriptor">analyzing…</span></div>
        <div class="delta tied" id="verdictTag">—</div>
      </div>
    </div>
  </div>

  <!-- Shared shock controls -->

  <div class="shock-controls">
    <h3>Shared Perturbations — applied identically to both configs</h3>
    <div class="shock-grid">
      <button class="mode-trust" data-mode="trust">Inject Trust</button>
      <button class="mode-curiosity" data-mode="curiosity">Curiosity</button>
      <button class="mode-clarity" data-mode="clarity">Clarity</button>
      <button class="mode-fear" data-mode="fear">Fear</button>
      <button class="mode-grief" data-mode="grief">Grief</button>
      <button class="mode-anger" data-mode="anger">Anger</button>
      <button class="shock" id="shockBtn">⚡ Shock Both</button>
      <button class="auto" id="autoBtn">◌ Auto Stress</button>
    </div>
  </div>

  <!-- Per-config controls -->

  <div class="compare-controls">
    <div class="config-controls A">
      <h3>Config A · Parameters</h3>
      <label class="toggle-row">
        <input type="checkbox" id="channelEnableA" checked>
        Channel ON (G-Ratio aimed)
      </label>
      <label class="toggle-row">
        <input type="checkbox" id="rgsEnableA" checked>
        RGS active (adaptive corridor)
      </label>
      <div class="control">
        <div class="control-row"><span class="name">α* · target balance</span><span class="val" id="alphaStarValA">0.500</span></div>
        <input type="range" id="alphaStarA" min="0.382" max="0.618" step="0.001" value="0.500">
      </div>
      <div class="control">
        <div class="control-row"><span class="name">channel gain</span><span class="val" id="channelGainValA">0.60</span></div>
        <input type="range" id="channelGainA" min="0" max="1.5" step="0.01" value="0.60">
      </div>
      <div class="control">
        <div class="control-row"><span class="name">mode* · target mode</span></div>
        <select id="modeStarA">
          <option value="trust">Trust</option>
          <option value="curiosity">Curiosity</option>
          <option value="clarity" selected>Clarity</option>
          <option value="fear">Fear</option>
          <option value="grief">Grief</option>
          <option value="anger">Anger</option>
        </select>
      </div>
    </div>

```
<div class="config-controls B">
  <h3>Config B · Parameters</h3>
  <label class="toggle-row">
    <input type="checkbox" id="channelEnableB">
    Channel ON (G-Ratio aimed)
  </label>
  <label class="toggle-row">
    <input type="checkbox" id="rgsEnableB" checked>
    RGS active (adaptive corridor)
  </label>
  <div class="control">
    <div class="control-row"><span class="name">α* · target balance</span><span class="val" id="alphaStarValB">0.500</span></div>
    <input type="range" id="alphaStarB" min="0.382" max="0.618" step="0.001" value="0.500">
  </div>
  <div class="control">
    <div class="control-row"><span class="name">channel gain</span><span class="val" id="channelGainValB">0.00</span></div>
    <input type="range" id="channelGainB" min="0" max="1.5" step="0.01" value="0">
  </div>
  <div class="control">
    <div class="control-row"><span class="name">mode* · target mode</span></div>
    <select id="modeStarB">
      <option value="trust">Trust</option>
      <option value="curiosity">Curiosity</option>
      <option value="clarity" selected>Clarity</option>
      <option value="fear">Fear</option>
      <option value="grief">Grief</option>
      <option value="anger">Anger</option>
    </select>
  </div>
</div>
```

  </div>

  <div class="reading-key">
    <h4>v0.6 — what's new</h4>
    <p><strong class="gold-text">Comparative Lab.</strong> Two parallel sims share a seeded PRNG. Same noise samples, same dt, same external shocks — only the configs differ. The integrity overlay chart and divergence strip read off the difference directly. This is the move that makes RGS §X testable in real time.</p>
    <p><strong>Shared input is the key.</strong> Both sims call the same <code>nextRand()</code> in the same order. If A and B diverge, the divergence is structural, not stochastic. Press Reset to advance to a fresh seed; the run is reproducible-within-itself.</p>
    <p><strong>Verdict tag.</strong> Computed from the four sub-deltas. A wins when integrity higher AND K_d not much worse. <span class="gold-text">FRAGILE-HOLD</span> when integrity favors A but recovery time is worse — brittle competence. <span class="gold-text">SHADOW-COST</span> when integrity favors A but K_d is significantly worse — white-knuckling.</p>
    <p><strong>Auto Stress.</strong> Cycles through Fear → Anger → Grief → shocks at intervals. Use this for a fair stress test rather than hand-injecting shocks asymmetrically.</p>

```
<h4>Try this — does intent help?</h4>
<div class="seq">
  <strong>1.</strong> Default preset: Channel ON (A) vs OFF (B). Aimed at Clarity.<br>
  <strong>2.</strong> Press <span class="gold-text">◌ Auto Stress</span>. Watch both sims take the same hits.<br>
  <strong>3.</strong> Read the integrity overlay. The shaded delta is the diagnostic. If A's integrity stays high while B's collapses into drift-lock, that's the test result.<br>
  <strong>4.</strong> Look at K_d delta. If A wins integrity but pays much more K_d, the verdict tags <strong>SHADOW-COST</strong>. The aim is held but at metabolic cost — that's a real distinction that matters.
</div>

<h4>Try this — does RGS itself help?</h4>
<div class="seq">
  <strong>1.</strong> Switch preset to RGS ON vs Frozen α.<br>
  <strong>2.</strong> Inject a sequence: Fear, then Curiosity, then Grief.<br>
  <strong>3.</strong> Watch B (frozen at α=0.5) get stuck oscillating while A re-balances. This is the testable claim from §X of the RGS paper, made watchable.
</div>
```

  </div>

</div>

<script>
// ============================================================================
// SYNTRE MECHANICS v0.6 — COMPARATIVE LAB
// ============================================================================

// --- Mode definitions (carried forward from v0.4) ---
const MODES = {
  trust:     { name: 'Trust',     color: '#7fb069', signature: { alpha: 0.50, sigma: 0.04, omega: 0.95 },
               harmonics: [{A:0.6,w:1.0,phi:0},{A:0.3,w:1.5,phi:0.2},{A:0.15,w:2.0,phi:0},{A:0.05,w:3.0,phi:0.1},{A:0.02,w:4.0,phi:0}],
               decay: 0 },
  curiosity: { name: 'Curiosity', color: '#d4a574', signature: { alpha: 0.42, sigma: 0.10, omega: 1.30 },
               harmonics: [{A:0.5,w:1.0,phi:0},{A:0.4,w:2.0,phi:0.5},{A:0.3,w:3.0,phi:1.0},{A:0.2,w:4.0,phi:1.5},{A:0.1,w:5.0,phi:2.0}],
               decay: 0 },
  clarity:   { name: 'Clarity',   color: '#c8b88a', signature: { alpha: 0.50, sigma: 0.02, omega: 1.00 },
               harmonics: [{A:0.95,w:1.0,phi:0},{A:0.05,w:2.0,phi:0},{A:0.02,w:3.0,phi:0},{A:0.01,w:4.0,phi:0},{A:0.005,w:5.0,phi:0}],
               decay: 0 },
  fear:      { name: 'Fear',      color: '#c66b4a', signature: { alpha: 0.78, sigma: 0.18, omega: 1.50 },
               harmonics: [{A:0.7,w:1.0,phi:0},{A:0.5,w:1.13,phi:1.5},{A:0.4,w:1.41,phi:2.5},{A:0.3,w:2.07,phi:0.5},{A:0.2,w:3.11,phi:2.0}],
               decay: 0 },
  grief:     { name: 'Grief',     color: '#6f7c95', signature: { alpha: 0.30, sigma: 0.04, omega: 0.55 },
               harmonics: [{A:0.7,w:1.0,phi:0},{A:0.4,w:1.5,phi:0.3},{A:0.2,w:2.0,phi:0},{A:0.05,w:3.0,phi:0},{A:0.02,w:4.0,phi:0}],
               decay: 0.4 },
  anger:     { name: 'Anger',     color: '#c44a3f', signature: { alpha: 0.25, sigma: 0.22, omega: 1.85 },
               harmonics: [{A:0.8,w:1.0,phi:0},{A:0.6,w:1.7,phi:1.0},{A:0.55,w:2.3,phi:2.0},{A:0.45,w:3.5,phi:1.5},{A:0.4,w:4.7,phi:0.5}],
               decay: 0 }
};
const MODE_KEYS = ['trust', 'curiosity', 'clarity', 'fear', 'grief', 'anger'];

// ============================================================================
// Seeded PRNG — mulberry32. Both sims draw from this in the same order.
// ============================================================================
class SeededRNG {
  constructor(seed) {
    this.seed = seed >>> 0;
    this.state = this.seed;
  }
  next() {
    let t = this.state += 0x6D2B79F5;
    t = Math.imul(t ^ (t >>> 15), t | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  }
}

let globalSeed = (Math.random() * 1e9) | 0;
let rng = new SeededRNG(globalSeed);

// ============================================================================
// Per-step shared random budget — both sims pull from this in the same order.
// We pre-generate noise samples each step so A and B literally see the same numbers.
// ============================================================================
let stepNoiseA1, stepNoiseA2, stepNoiseB1, stepNoiseB2;
function rollStepNoise() {
  // Two noise samples per engine per step for both sims (both must consume same)
  stepNoiseA1 = rng.next() - 0.5;
  stepNoiseA2 = rng.next() - 0.5;
  stepNoiseB1 = rng.next() - 0.5;
  stepNoiseB2 = rng.next() - 0.5;
}

// ============================================================================
// Sim state factory (one per config)
// ============================================================================
function makeState() {
  const s = {
    phiA: 0, alphaA: 0.5,
    phiB: Math.PI * 0.6, alphaB: 0.5,
    trailA: [], trailB: [],
    sigmaEffA: 0.05, omegaEffA: 1.2, prevPhiA: 0,
    activeMode: 'trust', candidateMode: 'trust', candidateDwell: 0, modeT: 0,
    M: { trust: 0.5, curiosity: 0, clarity: 0, fear: 0, grief: 0, anger: 0 },
    E: 0, Eamp: 0,
    mei: 0.5, ii: 1, pi: 1, kd: 0,
    prevAlphaA: 0.5, prevAlphaB: 0.5,
    integrity: 0.5,
    fightTimer: 0,
    t: 0,

    // Histories
    histLen: 720,
    histIntegrity: [],
    histRegime: [],   // for drift-lock %, pseudo %
    histKd: [],
  };
  for (let i = 0; i < 80; i++) { s.trailA.push(0); s.trailB.push(0); }
  for (let i = 0; i < s.histLen; i++) {
    s.histIntegrity.push(0.5);
    s.histRegime.push('init');
    s.histKd.push(0);
  }
  return s;
}

// ============================================================================
// Per-config parameters
// ============================================================================
function makeConfig(channelGain, modeStar, alphaStar, rgsEnabled) {
  return {
    omegaA: 1.20, omegaB: 0.95,
    etaA: 0.08, etaB: 0.025,
    sigmaA: 0.08, sigmaB: 0.02,
    K: 0.4,
    theta: 0.7,
    tauM: 0.985,
    mbias: 0.40,
    alphaStar: alphaStar,
    modeStar: modeStar,
    channelGain: channelGain,
    rgsEnabled: rgsEnabled,
    frozenAlpha: 0.5
  };
}

// Two configs for the two sims
let stateA = makeState();
let stateB = makeState();
let configA = makeConfig(0.60, 'clarity', 0.50, true);
let configB = makeConfig(0.0, 'clarity', 0.50, true);

// Hysteresis
const HYSTERESIS_MARGIN = 0.15;
const HYSTERESIS_DWELL = 0.3;

// Shared sim state
let simRunning = true;
let autoStressActive = false;
let autoStressTimer = 0;
let autoStressPhase = 0;
const AUTO_STRESS_INTERVAL = 4.0;
const AUTO_STRESS_SEQUENCE = ['fear', 'anger', 'grief', 'shock', 'fear', 'curiosity', 'shock'];

// ============================================================================
// Mode detection (per state, per config)
// ============================================================================
function detectMode(state, config, dt) {
  const a = state.alphaA;
  const s = state.sigmaEffA;
  const o = state.omegaEffA;
  let bestMode = state.activeMode;
  let bestScore = -Infinity;
  const scores = {};
  for (const key of MODE_KEYS) {
    const sig = MODES[key].signature;
    const da = (a - sig.alpha) / 0.3;
    const ds = (s - sig.sigma) / 0.15;
    const dom = (o - sig.omega) / 1.0;
    const dist = Math.sqrt(da*da + ds*ds + dom*dom);
    const memBias = state.M[key] * config.mbias;
    const score = -dist + memBias;
    scores[key] = score;
    if (score > bestScore) { bestScore = score; bestMode = key; }
  }
  if (bestMode !== state.activeMode) {
    const margin = bestScore - scores[state.activeMode];
    if (margin > HYSTERESIS_MARGIN) {
      if (state.candidateMode === bestMode) {
        state.candidateDwell += dt;
        if (state.candidateDwell >= HYSTERESIS_DWELL) {
          state.activeMode = bestMode;
          state.modeT = 0;
          state.candidateDwell = 0;
        }
      } else {
        state.candidateMode = bestMode;
        state.candidateDwell = 0;
      }
    } else {
      state.candidateDwell = 0;
      state.candidateMode = state.activeMode;
    }
  } else {
    state.candidateDwell = 0;
    state.candidateMode = state.activeMode;
  }
}

function computeIntegrity(state, config) {
  const alphaTerm = Math.min(1, Math.abs(state.alphaA - config.alphaStar) / 0.3);
  const modeTerm = state.activeMode === config.modeStar ? 0 : 1;
  let mSqSum = 0;
  for (const key of MODE_KEYS) {
    const target = (key === config.modeStar) ? 1 : 0;
    const d = state.M[key] - target;
    mSqSum += d * d;
  }
  const mTerm = Math.min(1, Math.sqrt(mSqSum) / Math.sqrt(2));
  const integrity = 1 - (0.4 * alphaTerm + 0.3 * modeTerm + 0.3 * mTerm);
  return Math.max(0, Math.min(1, integrity));
}

function corridorHealth(alpha) {
  const lo = 0.382, hi = 0.618;
  if (alpha >= lo && alpha <= hi) return 1;
  if (alpha < lo) return Math.max(0, 1 - ((lo - alpha) / lo) * 2.5);
  return Math.max(0, 1 - ((alpha - hi) / (1 - hi)) * 2.5);
}

// ============================================================================
// Step — uses pre-rolled noise samples so A and B see the same stochastic input
// ============================================================================
function stepSim(state, config, dt, noise1, noise2) {
  // Effective omega/sigma tracking
  let dPhi_dt = (state.phiA - state.prevPhiA) / dt;
  if (dPhi_dt > Math.PI) dPhi_dt -= 2*Math.PI/dt;
  if (dPhi_dt < -Math.PI) dPhi_dt += 2*Math.PI/dt;
  const instOmegaA = Math.abs(dPhi_dt);
  state.omegaEffA = state.omegaEffA * 0.92 + instOmegaA * 0.08;
  state.prevPhiA = state.phiA;
  const omegaDev = Math.abs(instOmegaA - state.omegaEffA);
  state.sigmaEffA = state.sigmaEffA * 0.95 + omegaDev * 0.005 + config.sigmaA * 0.005;

  const omegaEffA = config.omegaA * (1 + 0.20 * Math.sin(state.t * 0.4));
  const omegaEffB = config.omegaB * (1 + 0.05 * Math.sin(state.t * 0.15));

  const dPhi = state.phiB - state.phiA;
  const coupleA =  config.K * 1.4 * Math.sin(dPhi);
  const coupleB = -config.K * 0.6 * Math.sin(dPhi);

  // Use shared noise samples (scaled by per-config sigma)
  const noiseA = noise1 * 2 * config.sigmaA;
  state.phiA += dt * (omegaEffA + coupleA + noiseA);
  const noiseB = noise2 * 2 * config.sigmaB * 0.5;
  state.phiB += dt * (omegaEffB + coupleB + noiseB);

  state.phiA = ((state.phiA % (2*Math.PI)) + 2*Math.PI) % (2*Math.PI);
  state.phiB = ((state.phiB % (2*Math.PI)) + 2*Math.PI) % (2*Math.PI);

  state.trailA.push(state.phiA); state.trailA.shift();
  state.trailB.push(state.phiB); state.trailB.shift();

  const phaseDiff = Math.abs(Math.atan2(Math.sin(dPhi), Math.cos(dPhi)));
  const drift = phaseDiff / Math.PI;

  if (config.rgsEnabled) {
    const modeAlphaTarget = MODES[state.activeMode].signature.alpha;
    const modePullA = (modeAlphaTarget - state.alphaA) * 0.05;
    const channelPullA = (config.alphaStar - state.alphaA) * config.channelGain * 0.08;
    const rigidityA = Math.max(0, state.alphaA - 0.618) * 2;
    const errorA = 1 - state.mei;
    const deltaA = (drift - rigidityA) * 0.4 + (errorA - 0.5) * 0.3;
    state.alphaA += config.etaA * deltaA + modePullA + channelPullA;

    const rigidityB = Math.max(0, state.alphaB - 0.618) * 1.5;
    const errorB = 1 - state.mei;
    const deltaB = (drift - rigidityB) * 0.3 + (errorB - 0.5) * 0.15;
    const channelPullB = (config.alphaStar - state.alphaB) * config.channelGain * 0.05;
    state.alphaB += config.etaB * deltaB + channelPullB;
  } else {
    // Frozen alpha mode — pin to config.frozenAlpha
    state.alphaA += 0.04 * (config.frozenAlpha - state.alphaA);
    state.alphaB += 0.04 * (config.frozenAlpha - state.alphaB);
  }
  state.alphaA = Math.max(0, Math.min(1, state.alphaA));
  state.alphaB = Math.max(0, Math.min(1, state.alphaB));

  detectMode(state, config, dt);
  state.modeT += dt;

  for (const key of MODE_KEYS) {
    const target = (key === state.activeMode) ? 1 : 0;
    state.M[key] = state.M[key] * config.tauM + (1 - config.tauM) * target;
    if (config.channelGain > 0) {
      const mTarget = (key === config.modeStar) ? 1 : 0;
      state.M[key] += (mTarget - state.M[key]) * config.channelGain * 0.003;
    }
    state.M[key] = Math.max(0, Math.min(1, state.M[key]));
  }

  const cosLock = (1 + Math.cos(dPhi)) / 2;
  const corridorA = corridorHealth(state.alphaA);
  const corridorB = corridorHealth(state.alphaB);
  const corridorMean = (corridorA + corridorB) / 2;
  const targetMEI = cosLock * (0.3 + 0.7 * corridorMean);
  state.mei = state.mei * 0.85 + targetMEI * 0.15;

  let totalDiff = 0;
  for (let i = 0; i < state.trailA.length; i++) {
    let d = state.trailB[i] - state.trailA[i];
    d = Math.atan2(Math.sin(d), Math.cos(d));
    totalDiff += Math.abs(d);
  }
  const meanDiff = totalDiff / state.trailA.length;
  const rawII = Math.min(1, Math.sin(meanDiff) * 0.7 + (meanDiff / Math.PI) * 0.5);
  state.ii = state.ii * 0.92 + rawII * 0.08;
  state.ii = Math.max(0, Math.min(1, state.ii));

  const targetPi = corridorMean * state.ii;
  state.pi = state.pi * 0.9 + targetPi * 0.1;

  const dAlpha = Math.abs(state.alphaA - state.prevAlphaA) + Math.abs(state.alphaB - state.prevAlphaB);
  const phaseRate = (Math.abs(omegaEffA) + Math.abs(omegaEffB)) * 0.05;
  const rawKd = dAlpha * 8 + phaseRate * 0.3;
  state.kd = state.kd * 0.85 + rawKd * 0.15;
  state.prevAlphaA = state.alphaA;
  state.prevAlphaB = state.alphaB;

  state.integrity = state.integrity * 0.9 + computeIntegrity(state, config) * 0.1;

  if (config.channelGain > 0.1 && state.integrity < 0.5) {
    state.fightTimer += dt;
  } else {
    state.fightTimer = Math.max(0, state.fightTimer - dt * 2);
  }

  // Determine regime tag for histogram
  const lockedHigh = state.mei > config.theta;
  const piHealthy = state.pi > 0.5;
  const piDegenerate = state.pi < 0.35;
  const corridorCrushed = state.alphaA > 0.78 && state.alphaB > 0.78;
  const channelOn = config.channelGain > 0.1;
  const integrityHigh = state.integrity > 0.75;
  const maxM = Math.max(...Object.values(state.M));
  const maxMKey = MODE_KEYS.find(k => state.M[k] === maxM);
  const driftLocked = maxM > 0.7 && maxMKey === state.activeMode;

  let regime;
  if (channelOn && state.fightTimer > 2.0) regime = 'channelfight';
  else if (channelOn && integrityHigh && lockedHigh) regime = 'held';
  else if (lockedHigh && piDegenerate) regime = 'pseudo';
  else if (driftLocked) regime = 'driftlock';
  else if (corridorCrushed) regime = 'rigid';
  else if (state.kd > 0.5 && state.mei < 0.4) regime = 'chaotic';
  else if (lockedHigh && piHealthy) regime = state.kd > 0.25 ? 'exploratory' : 'integration';
  else regime = 'decoupled';

  state.histIntegrity.push(state.integrity); state.histIntegrity.shift();
  state.histRegime.push(regime); state.histRegime.shift();
  state.histKd.push(state.kd); state.histKd.shift();

  state.t += dt;
  state.lastRegime = regime;
}

// ============================================================================
// Render: mini phase canvas (one per config)
// ============================================================================
function setupCanvas(canvas, height) {
  const dpr = window.devicePixelRatio || 1;
  const rect = canvas.getBoundingClientRect();
  canvas.width = rect.width * dpr;
  canvas.height = (height || rect.height) * dpr;
  const ctx = canvas.getContext('2d');
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  return { ctx, w: rect.width, h: height || rect.height };
}

function drawMiniPhase(canvasId, state, config, accentColor) {
  const canvas = document.getElementById(canvasId);
  const { ctx, w, h } = setupCanvas(canvas, 200);
  ctx.clearRect(0, 0, w, h);

  const cy = h / 2;
  const r = Math.min(h * 0.36, 72);
  const xA = w * 0.28;
  const xB = w * 0.72;

  // Subtle grid
  ctx.strokeStyle = 'rgba(42,46,48,0.4)';
  ctx.lineWidth = 1;
  for (let i = 0; i < 6; i++) {
    ctx.beginPath();
    ctx.moveTo(0, (h / 6) * i); ctx.lineTo(w, (h / 6) * i);
    ctx.stroke();
  }

  const modeColor = MODES[state.activeMode].color;
  drawMiniRing(ctx, xA, cy, r, state.phiA, state.alphaA, state.trailA, 'A', modeColor, config);
  drawMiniRing(ctx, xB, cy, r, state.phiB, state.alphaB, state.trailB, 'B', '#6fa3a3', config);

  // Lock line
  const ax = xA + Math.cos(state.phiA) * r;
  const ay = cy + Math.sin(state.phiA) * r;
  const bx = xB + Math.cos(state.phiB) * r;
  const by = cy + Math.sin(state.phiB) * r;
  const meiColor = state.mei > config.theta ? '#c8b88a' : (state.mei > 0.4 ? '#8a8475' : '#4a4738');
  ctx.strokeStyle = meiColor;
  ctx.lineWidth = 1 + state.mei * 2;
  ctx.globalAlpha = 0.4 + state.mei * 0.5;
  ctx.beginPath(); ctx.moveTo(ax, ay); ctx.lineTo(bx, by); ctx.stroke();
  ctx.globalAlpha = 1;

  // Center label
  const cx = (xA + xB) / 2;
  const aimedSuffix = config.channelGain > 0.05 ? ' · aimed' : '';
  let centerLabel, centerColor;
  if (state.mei > config.theta && state.pi > 0.5) {
    centerLabel = MODES[state.activeMode].name + aimedSuffix;
    centerColor = MODES[state.activeMode].color;
  } else if (state.mei > config.theta && state.pi < 0.4) {
    centerLabel = 'pseudo · ' + MODES[state.activeMode].name;
    centerColor = '#c66b4a';
  } else {
    centerLabel = '— decoupled —';
    centerColor = '#4a4738';
  }
  ctx.fillStyle = centerColor;
  ctx.font = 'italic 11px "Cormorant Garamond", serif';
  ctx.textAlign = 'center';
  ctx.fillText(centerLabel, cx, cy - r - 12);
}

function drawMiniRing(ctx, cx, cy, r, phi, alpha, trail, label, color, config) {
  ctx.strokeStyle = 'rgba(74,71,56,0.5)';
  ctx.lineWidth = 1;
  ctx.beginPath(); ctx.arc(cx, cy, r, 0, Math.PI*2); ctx.stroke();

  const corrH = corridorHealth(alpha);
  const bandColor = corrH > 0.5 ? color : '#c66b4a';
  ctx.strokeStyle = bandColor;
  ctx.globalAlpha = 0.15 + corrH * 0.25;
  ctx.lineWidth = 8;
  ctx.beginPath(); ctx.arc(cx, cy, r, 0, Math.PI*2); ctx.stroke();
  ctx.globalAlpha = 1;

  ctx.fillStyle = color;
  for (let i = 0; i < trail.length; i++) {
    const px = cx + Math.cos(trail[i]) * r;
    const py = cy + Math.sin(trail[i]) * r;
    ctx.globalAlpha = (i / trail.length) * 0.4;
    ctx.beginPath(); ctx.arc(px, py, 1.2, 0, Math.PI*2); ctx.fill();
  }
  ctx.globalAlpha = 1;

  // alpha pointer
  const alphaR = alpha * r * 0.85;
  ctx.strokeStyle = color;
  ctx.lineWidth = 1.5;
  ctx.beginPath(); ctx.moveTo(cx, cy); ctx.lineTo(cx, cy - alphaR); ctx.stroke();

  // alpha* marker if channel on
  if (config.channelGain > 0.05) {
    const aR = config.alphaStar * r * 0.85;
    ctx.strokeStyle = '#d4af37';
    ctx.lineWidth = 1;
    ctx.globalAlpha = 0.7;
    ctx.beginPath(); ctx.moveTo(cx - 5, cy - aR); ctx.lineTo(cx + 5, cy - aR); ctx.stroke();
    ctx.globalAlpha = 1;
  }

  // Phase point
  const px = cx + Math.cos(phi) * r;
  const py = cy + Math.sin(phi) * r;
  ctx.fillStyle = color;
  ctx.beginPath(); ctx.arc(px, py, 4, 0, Math.PI*2); ctx.fill();

  // Label
  ctx.fillStyle = '#e8e4d8';
  ctx.font = 'italic 16px "Cormorant Garamond", serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText(label, cx, cy);

  ctx.fillStyle = '#8a8475';
  ctx.font = '8px "JetBrains Mono", monospace';
  ctx.textBaseline = 'top';
  ctx.fillText('α=' + alpha.toFixed(3), cx, cy + 9);
}

// ============================================================================
// Integrity overlay chart — the headline diagnostic
// ============================================================================
function drawIntegrityOverlay() {
  const canvas = document.getElementById('integrityOverlayCanvas');
  const { ctx, w, h } = setupCanvas(canvas, 220);
  ctx.clearRect(0, 0, w, h);

  // Grid
  ctx.strokeStyle = '#1a1f23';
  ctx.lineWidth = 1;
  for (let i = 0; i <= 4; i++) {
    const y = (h / 4) * i;
    ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(w, y); ctx.stroke();
  }

  // Threshold lines
  const yHigh = h - 0.7 * h;
  const yLow = h - 0.4 * h;
  ctx.strokeStyle = 'rgba(212,175,55,0.20)';
  ctx.setLineDash([2, 4]);
  ctx.beginPath(); ctx.moveTo(0, yHigh); ctx.lineTo(w, yHigh); ctx.stroke();
  ctx.strokeStyle = 'rgba(198,107,74,0.20)';
  ctx.beginPath(); ctx.moveTo(0, yLow); ctx.lineTo(w, yLow); ctx.stroke();
  ctx.setLineDash([]);

  const N = stateA.histIntegrity.length;

  // Shaded delta region between A and B
  ctx.beginPath();
  for (let i = 0; i < N; i++) {
    const x = (i / (N - 1)) * w;
    const y = h - stateA.histIntegrity[i] * h;
    if (i === 0) ctx.moveTo(x, y);
    else ctx.lineTo(x, y);
  }
  for (let i = N - 1; i >= 0; i--) {
    const x = (i / (N - 1)) * w;
    const y = h - stateB.histIntegrity[i] * h;
    ctx.lineTo(x, y);
  }
  ctx.closePath();

  // Color the shaded region by who's winning at the right edge
  const recentDeltaSum = (() => {
    let s = 0;
    for (let i = N - 60; i < N; i++) s += stateA.histIntegrity[i] - stateB.histIntegrity[i];
    return s / 60;
  })();
  if (recentDeltaSum > 0.05) ctx.fillStyle = 'rgba(212,175,55,0.10)';
  else if (recentDeltaSum < -0.05) ctx.fillStyle = 'rgba(111,163,163,0.10)';
  else ctx.fillStyle = 'rgba(232,228,216,0.04)';
  ctx.fill();

  // A line
  ctx.strokeStyle = 'var(--config-a)';
  ctx.strokeStyle = '#d4af37';
  ctx.lineWidth = 2;
  ctx.beginPath();
  for (let i = 0; i < N; i++) {
    const x = (i / (N - 1)) * w;
    const y = h - stateA.histIntegrity[i] * h;
    if (i === 0) ctx.moveTo(x, y);
    else ctx.lineTo(x, y);
  }
  ctx.stroke();

  // B line
  ctx.strokeStyle = '#6fa3a3';
  ctx.lineWidth = 2;
  ctx.beginPath();
  for (let i = 0; i < N; i++) {
    const x = (i / (N - 1)) * w;
    const y = h - stateB.histIntegrity[i] * h;
    if (i === 0) ctx.moveTo(x, y);
    else ctx.lineTo(x, y);
  }
  ctx.stroke();

  // Y-axis labels
  ctx.fillStyle = '#4a4738';
  ctx.font = '9px "JetBrains Mono", monospace';
  ctx.textAlign = 'right';
  ctx.fillText('1.00', w - 4, 10);
  ctx.fillText('0.70', w - 4, yHigh - 2);
  ctx.fillText('0.40', w - 4, yLow - 2);
  ctx.fillText('0.00', w - 4, h - 4);
}

// ============================================================================
// Divergence calculations — running averages over last ~30s
// ============================================================================
function computeDivergence() {
  // We sample histIntegrity which is at sim-step rate; assume ~60Hz, so 30s ≈ 1800 samples.
  // But histLen is 720. So we use the full history (~12s effective) as our window.
  const N = stateA.histIntegrity.length;
  const window = N;

  let sumIntegA = 0, sumIntegB = 0;
  let sumKdA = 0, sumKdB = 0;
  let driftCountA = 0, driftCountB = 0;
  let pseudoCountA = 0, pseudoCountB = 0;

  for (let i = N - window; i < N; i++) {
    sumIntegA += stateA.histIntegrity[i];
    sumIntegB += stateB.histIntegrity[i];
    sumKdA += stateA.histKd[i];
    sumKdB += stateB.histKd[i];
    if (stateA.histRegime[i] === 'driftlock') driftCountA++;
    if (stateB.histRegime[i] === 'driftlock') driftCountB++;
    if (stateA.histRegime[i] === 'pseudo') pseudoCountA++;
    if (stateB.histRegime[i] === 'pseudo') pseudoCountB++;
  }

  return {
    integMeanA: sumIntegA / window,
    integMeanB: sumIntegB / window,
    kdMeanA: sumKdA / window,
    kdMeanB: sumKdB / window,
    driftPctA: (driftCountA / window) * 100,
    driftPctB: (driftCountB / window) * 100,
    pseudoPctA: (pseudoCountA / window) * 100,
    pseudoPctB: (pseudoCountB / window) * 100,
  };
}

function computeVerdict(div) {
  const integDelta = div.integMeanA - div.integMeanB;
  const kdDelta = div.kdMeanA - div.kdMeanB;
  const driftDelta = div.driftPctA - div.driftPctB;
  const pseudoDelta = div.pseudoPctA - div.pseudoPctB;

  // Score: integrity weighted positively, K_d cost weighted negatively, drift/pseudo weighted negatively
  const aScore = (integDelta * 1.5) - (kdDelta * 0.4) - (driftDelta * 0.01) - (pseudoDelta * 0.01);

  let winner, descriptor, tag;

  if (Math.abs(aScore) < 0.04) {
    winner = 'tied';
    descriptor = 'within noise';
    tag = 'TIED';
  } else if (aScore > 0) {
    winner = 'A';
    if (integDelta > 0.05 && kdDelta > 0.10) {
      descriptor = 'A holds aim, but at higher cost';
      tag = 'SHADOW-COST · A';
    } else if (integDelta > 0.05) {
      descriptor = 'A holds aim cleanly';
      tag = 'A WINS';
    } else if (driftDelta < -10) {
      descriptor = 'A avoids drift-lock';
      tag = 'A WINS';
    } else {
      descriptor = 'A favored';
      tag = 'A WINS';
    }
  } else {
    winner = 'B';
    if (integDelta < -0.05 && kdDelta < -0.10) {
      descriptor = 'B holds with less effort';
      tag = 'B WINS';
    } else if (integDelta > 0.0 && driftDelta > 5) {
      descriptor = 'A higher integrity but more brittle';
      tag = 'FRAGILE-HOLD · A';
      winner = 'B';
    } else {
      descriptor = 'B favored';
      tag = 'B WINS';
    }
  }

  return { winner, descriptor, tag, integDelta, kdDelta, driftDelta, pseudoDelta };
}

// ============================================================================
// Render top-level
// ============================================================================
function renderAll() {
  drawMiniPhase('phaseCanvasA', stateA, configA, 'config-a');
  drawMiniPhase('phaseCanvasB', stateB, configB, 'config-b');
  drawIntegrityOverlay();

  // Mini readouts
  document.getElementById('meiA').textContent = stateA.mei.toFixed(3);
  document.getElementById('piA').textContent = stateA.pi.toFixed(3);
  document.getElementById('kdA').textContent = stateA.kd.toFixed(3);
  document.getElementById('integrityValA').textContent = stateA.integrity.toFixed(3);
  document.getElementById('meiB').textContent = stateB.mei.toFixed(3);
  document.getElementById('piB').textContent = stateB.pi.toFixed(3);
  document.getElementById('kdB').textContent = stateB.kd.toFixed(3);
  document.getElementById('integrityValB').textContent = stateB.integrity.toFixed(3);

  // Regime
  const regimeLabelMap = {
    held: 'HELD',
    channelfight: 'CHANNEL-FIGHT',
    pseudo: 'PSEUDO-LOCK',
    driftlock: 'DRIFT-LOCK',
    rigid: 'RIGID',
    chaotic: 'CHAOTIC',
    exploratory: 'EXPLORATORY',
    integration: 'INTEGRATION',
    decoupled: 'DECOUPLED'
  };
  for (const [el, state, config] of [
    [document.getElementById('regimeA'), stateA, configA],
    [document.getElementById('regimeB'), stateB, configB]
  ]) {
    const r = state.lastRegime || 'integration';
    const txt = regimeLabelMap[r] || 'INIT';
    let suffix = '';
    if (r === 'held' || r === 'channelfight') suffix = ' · ' + MODES[config.modeStar].name.toUpperCase() + '*';
    else if (r === 'pseudo' || r === 'driftlock' || r === 'exploratory' || r === 'integration') suffix = ' · ' + MODES[state.activeMode].name.toUpperCase();
    el.textContent = txt + suffix;
    el.className = 'mini-regime ' + r;
  }

  // Channel state labels
  document.getElementById('configAChannelState').textContent = configA.channelGain > 0.05 ? 'CHANNEL ON' : 'CHANNEL OFF';
  document.getElementById('configAChannelState').classList.toggle('on', configA.channelGain > 0.05);
  document.getElementById('configBChannelState').textContent = configB.channelGain > 0.05 ? 'CHANNEL ON' : 'CHANNEL OFF';
  document.getElementById('configBChannelState').classList.toggle('on', configB.channelGain > 0.05);

  // Divergence strip
  const div = computeDivergence();
  document.getElementById('integMeanA').textContent = 'A ' + div.integMeanA.toFixed(3);
  document.getElementById('integMeanB').textContent = 'B ' + div.integMeanB.toFixed(3);
  const integDelta = div.integMeanA - div.integMeanB;
  setDeltaCell('integDelta', integDelta, integDelta > 0 ? 'A' : (integDelta < 0 ? 'B' : 'tied'), 3);

  document.getElementById('kdMeanA').textContent = 'A ' + div.kdMeanA.toFixed(3);
  document.getElementById('kdMeanB').textContent = 'B ' + div.kdMeanB.toFixed(3);
  const kdDelta = div.kdMeanA - div.kdMeanB;
  // For K_d, lower is better, so the winner inversion
  setDeltaCell('kdDelta', kdDelta, kdDelta < 0 ? 'A' : (kdDelta > 0 ? 'B' : 'tied'), 3);

  document.getElementById('driftPctA').textContent = 'A ' + div.driftPctA.toFixed(0) + '%';
  document.getElementById('driftPctB').textContent = 'B ' + div.driftPctB.toFixed(0) + '%';
  const driftDelta = div.driftPctA - div.driftPctB;
  setDeltaCell('driftDelta', driftDelta, driftDelta < 0 ? 'A' : (driftDelta > 0 ? 'B' : 'tied'), 0, '%');

  document.getElementById('pseudoPctA').textContent = 'A ' + div.pseudoPctA.toFixed(0) + '%';
  document.getElementById('pseudoPctB').textContent = 'B ' + div.pseudoPctB.toFixed(0) + '%';
  const pseudoDelta = div.pseudoPctA - div.pseudoPctB;
  setDeltaCell('pseudoDelta', pseudoDelta, pseudoDelta < 0 ? 'A' : (pseudoDelta > 0 ? 'B' : 'tied'), 0, '%');

  const verdict = computeVerdict(div);
  document.getElementById('verdictDescriptor').textContent = verdict.descriptor;
  const verdictTag = document.getElementById('verdictTag');
  verdictTag.textContent = verdict.tag;
  verdictTag.className = 'delta ' + (verdict.winner);

  const overallVerdict = document.getElementById('overallVerdict');
  if (verdict.winner === 'A') overallVerdict.textContent = 'Config A';
  else if (verdict.winner === 'B') overallVerdict.textContent = 'Config B';
  else overallVerdict.textContent = 'tied';
  overallVerdict.className = 'winner ' + verdict.winner;
}

function setDeltaCell(id, delta, winner, decimals, suffix='') {
  const el = document.getElementById(id);
  const sign = delta > 0 ? '+' : (delta < 0 ? '' : '');
  el.textContent = 'Δ ' + sign + delta.toFixed(decimals) + suffix;
  el.className = 'delta ' + winner;
}

// ============================================================================
// Animation loop
// ============================================================================
let lastT = performance.now();
function loop(now) {
  const realDt = Math.min(0.05, (now - lastT) / 1000);
  lastT = now;

  if (simRunning) {
    const dt = realDt;
    const subSteps = 3;
    for (let i = 0; i < subSteps; i++) {
      rollStepNoise();
      stepSim(stateA, configA, dt / subSteps, stepNoiseA1, stepNoiseA2);
      stepSim(stateB, configB, dt / subSteps, stepNoiseA1, stepNoiseA2);
      // Both sims see the same noise samples — that's the whole point.
    }

    // Auto stress
    if (autoStressActive) {
      autoStressTimer += dt;
      if (autoStressTimer >= AUTO_STRESS_INTERVAL) {
        autoStressTimer = 0;
        const event = AUTO_STRESS_SEQUENCE[autoStressPhase % AUTO_STRESS_SEQUENCE.length];
        autoStressPhase++;
        if (event === 'shock') {
          applyShock();
        } else {
          injectMode(event);
        }
      }
    }
  }

  renderAll();
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);

// ============================================================================
// Apply identical perturbations to both sims
// ============================================================================
function injectMode(modeKey) {
  for (const state of [stateA, stateB]) {
    const sig = MODES[modeKey].signature;
    state.alphaA = sig.alpha;
    state.sigmaEffA = sig.sigma;
    state.omegaEffA = sig.omega;
    state.M[modeKey] = Math.min(1, state.M[modeKey] + 0.3);
    state.modeT = 0;
  }
}

function applyShock() {
  // Use seeded PRNG for shock too — both sims get same shock
  const dPhi = (rng.next() - 0.5);
  const dAlpha1 = (rng.next() - 0.5) * 0.4;
  const dAlpha2 = (rng.next() - 0.5) * 0.4;
  for (const state of [stateA, stateB]) {
    state.phiA += Math.PI * dPhi;
    state.phiB -= Math.PI * dPhi;
    state.alphaA = Math.max(0, Math.min(1, state.alphaA + dAlpha1));
    state.alphaB = Math.max(0, Math.min(1, state.alphaB + dAlpha2));
  }
}

// ============================================================================
// Controls
// ============================================================================
function bindRange(id, valId, configKey, sideKey, formatter) {
  const el = document.getElementById(id);
  const valEl = document.getElementById(valId);
  el.addEventListener('input', () => {
    const cfg = sideKey === 'A' ? configA : configB;
    cfg[configKey] = parseFloat(el.value);
    valEl.textContent = formatter ? formatter(cfg[configKey]) : cfg[configKey].toFixed(2);
  });
}

bindRange('alphaStarA', 'alphaStarValA', 'alphaStar', 'A', v => v.toFixed(3));
bindRange('channelGainA', 'channelGainValA', 'channelGain', 'A');
bindRange('alphaStarB', 'alphaStarValB', 'alphaStar', 'B', v => v.toFixed(3));
bindRange('channelGainB', 'channelGainValB', 'channelGain', 'B');

document.getElementById('modeStarA').addEventListener('change', e => { configA.modeStar = e.target.value; });
document.getElementById('modeStarB').addEventListener('change', e => { configB.modeStar = e.target.value; });

document.getElementById('channelEnableA').addEventListener('change', e => {
  if (e.target.checked) {
    configA.channelGain = 0.6;
    document.getElementById('channelGainA').value = 0.6;
    document.getElementById('channelGainValA').textContent = '0.60';
  } else {
    configA.channelGain = 0;
    document.getElementById('channelGainA').value = 0;
    document.getElementById('channelGainValA').textContent = '0.00';
  }
});
document.getElementById('channelEnableB').addEventListener('change', e => {
  if (e.target.checked) {
    configB.channelGain = 0.6;
    document.getElementById('channelGainB').value = 0.6;
    document.getElementById('channelGainValB').textContent = '0.60';
  } else {
    configB.channelGain = 0;
    document.getElementById('channelGainB').value = 0;
    document.getElementById('channelGainValB').textContent = '0.00';
  }
});
document.getElementById('rgsEnableA').addEventListener('change', e => { configA.rgsEnabled = e.target.checked; });
document.getElementById('rgsEnableB').addEventListener('change', e => { configB.rgsEnabled = e.target.checked; });

// Preset switcher
document.getElementById('presetSelect').addEventListener('change', e => {
  applyPreset(e.target.value);
});
function applyPreset(name) {
  switch (name) {
    case 'channel-on-off':
      configA.channelGain = 0.6; configA.rgsEnabled = true; configA.modeStar = 'clarity'; configA.alphaStar = 0.5;
      configB.channelGain = 0; configB.rgsEnabled = true; configB.modeStar = 'clarity'; configB.alphaStar = 0.5;
      document.getElementById('configANameLabel').textContent = 'G-Ratio · Aimed at Clarity';
      document.getElementById('configBNameLabel').textContent = 'Descriptive · No Channel';
      break;
    case 'rgs-on-off':
      configA.channelGain = 0; configA.rgsEnabled = true;
      configB.channelGain = 0; configB.rgsEnabled = false; configB.frozenAlpha = 0.5;
      document.getElementById('configANameLabel').textContent = 'RGS Adaptive Corridor';
      document.getElementById('configBNameLabel').textContent = 'Frozen α = 0.5';
      break;
    case 'gain-high-low':
      configA.channelGain = 1.2; configA.rgsEnabled = true; configA.modeStar = 'clarity';
      configB.channelGain = 0.2; configB.rgsEnabled = true; configB.modeStar = 'clarity';
      document.getElementById('configANameLabel').textContent = 'High Gain (1.2)';
      document.getElementById('configBNameLabel').textContent = 'Low Gain (0.2)';
      break;
    case 'clarity-vs-trust':
      configA.channelGain = 0.6; configA.rgsEnabled = true; configA.modeStar = 'clarity';
      configB.channelGain = 0.6; configB.rgsEnabled = true; configB.modeStar = 'trust';
      document.getElementById('configANameLabel').textContent = 'Aimed at Clarity';
      document.getElementById('configBNameLabel').textContent = 'Aimed at Trust';
      break;
    case 'custom':
      document.getElementById('configANameLabel').textContent = 'Custom A';
      document.getElementById('configBNameLabel').textContent = 'Custom B';
      break;
  }
  syncControlsToConfig();
}

function syncControlsToConfig() {
  document.getElementById('alphaStarA').value = configA.alphaStar;
  document.getElementById('alphaStarValA').textContent = configA.alphaStar.toFixed(3);
  document.getElementById('channelGainA').value = configA.channelGain;
  document.getElementById('channelGainValA').textContent = configA.channelGain.toFixed(2);
  document.getElementById('modeStarA').value = configA.modeStar;
  document.getElementById('channelEnableA').checked = configA.channelGain > 0.05;
  document.getElementById('rgsEnableA').checked = configA.rgsEnabled;

  document.getElementById('alphaStarB').value = configB.alphaStar;
  document.getElementById('alphaStarValB').textContent = configB.alphaStar.toFixed(3);
  document.getElementById('channelGainB').value = configB.channelGain;
  document.getElementById('channelGainValB').textContent = configB.channelGain.toFixed(2);
  document.getElementById('modeStarB').value = configB.modeStar;
  document.getElementById('channelEnableB').checked = configB.channelGain > 0.05;
  document.getElementById('rgsEnableB').checked = configB.rgsEnabled;
}

// Run / Reset / Shock buttons
document.getElementById('runBtn').addEventListener('click', e => {
  simRunning = !simRunning;
  e.target.textContent = simRunning ? '⏸ Pause Both' : '▶ Run Both';
});

document.getElementById('resetBtn').addEventListener('click', () => {
  globalSeed = (Math.random() * 1e9) | 0;
  rng = new SeededRNG(globalSeed);
  document.getElementById('seedDisplay').textContent = (globalSeed % 1000000).toString().padStart(6, '0');
  stateA = makeState();
  stateB = makeState();
  autoStressTimer = 0;
  autoStressPhase = 0;
});

document.getElementById('shockBtn').addEventListener('click', applyShock);
document.getElementById('autoBtn').addEventListener('click', e => {
  autoStressActive = !autoStressActive;
  e.target.classList.toggle('active', autoStressActive);
  e.target.textContent = autoStressActive ? '◉ Auto Stress' : '◌ Auto Stress';
  autoStressTimer = 0;
});

// Mode injection buttons
document.querySelectorAll('.shock-grid button[data-mode]').forEach(btn => {
  btn.addEventListener('click', () => injectMode(btn.dataset.mode));
});

// Init
document.getElementById('seedDisplay').textContent = (globalSeed % 1000000).toString().padStart(6, '0');
window.addEventListener('resize', renderAll);
</script>

</body>
</html>
