# Slopalytics Reference: Tokens, Palette & Component Recipes

All exact CSS custom properties, adaptive `light-dark()` color tables, SVG geometry conventions, and copy-paste helper recipes extracted from [slopalytics.com](https://slopalytics.com/) and adapted for inline rendering (T3 Code `html_preview` / `html_render`) and standalone HTML files. Unofficial community skill; not affiliated with Theo or T3 Code.

---

## 1. Full Adaptive Color Table

Use CSS `light-dark(lightHex, darkHex)` on `--slop-*` tokens. Never hardcode dark-only or light-only hex values inside HTML/SVG when the visual runs inside T3 Code (which switches between `#000000` dark and `#fcfcfc` light threads).

### Neutrals & Chrome

| Token | Light | Dark | Role |
|---|---|---|---|
| `--slop-bg` | `var(--background, #ffffff)` | `var(--background, #000000)` | SVG label halos (`paint-order: stroke`), dot outlines, stacked band hairlines. **Do not** set as `body` background in T3 `html_render`. |
| `--slop-surface` | `#f8f6f3` | `#0d0b0a` | Floating tooltips, settings popovers, diagram node fill, focused row tint |
| `--slop-hover` | `#f1eeea` | `#141210` | Table/list row hover wash, hovered bar column track |
| `--slop-line` | `#e8e4df` | `#1c1a18` | `1px` structural row dividers, horizontal dotted gridlines (`2 6` / `3 5`) |
| `--slop-line-2` | `#ccc5be` | `#36312d` | Axis baselines, tooltip/popover borders, checkbox borders, section dividers |
| `--slop-fg` | `#20201e` | `#ffffff` | Primary text, Pareto frontier dashed line, strong KPI numbers |
| `--slop-fg-2` | `#625d57` | `#aaa39d` | Subtitles, axis titles, share percentages, secondary labels |
| `--slop-fg-3` | `#77716c` | `#77716c` | Axis tick labels, dates, footnotes, rank numbers, zero baseline on balance charts |
| `--slop-accent` | `#806047` | `#c5ac98` | Active tab underline, checked boxes, inline links, active toggle text |
| `--slop-on-accent` | `#ffffff` | `#000000` | Checkmark glyph inside checked `--slop-accent` box |

### 20 Adaptive Data Hues (`light-dark(light, dark)`)

| Name | CSS Expression | Light Hex | Dark Hex | Typical Slopalytics Role |
|---|---|---|---|---|
| `terracotta` | `light-dark(#ae5235, #df9477)` | `#ae5235` | `#df9477` | **Hero Primary** (Claude Code / Opus / Series 1) |
| `ember` | `light-dark(#903e2b, #cc785c)` | `#903e2b` | `#cc785c` | Deep warm rust (Fable / Series 1b / Peak) |
| `clay` | `light-dark(#bd6948, #f0b99f)` | `#bd6948` | `#f0b99f` | Soft peach-rust (Sonnet) |
| `sienna` | `light-dark(#c4805f, #b98a74)` | `#c4805f` | `#b98a74` | Muted terracotta (Haiku) |
| `tangerine` | `light-dark(#b85212, #ff8b45)` | `#b85212` | `#ff8b45` | High-energy orange accent (Xiaomi / Alert) |
| `chalk` | `light-dark(#303840, #f1f3f5)` | `#303840` | `#f1f3f5` | **Stark Contrast Foil** (Codex / Astra / Series 2) |
| `silver` | `light-dark(#586878, #c5cbd3)` | `#586878` | `#c5cbd3` | Secondary steel (GPT-6.2 Sol) |
| `pewter` | `light-dark(#697788, #acb6c2)` | `#697788` | `#acb6c2` | Tertiary steel (GPT-6.1 Terra) |
| `slate` | `light-dark(#748292, #939daa)` | `#748292` | `#939daa` | Muted steel (GPT-6 Luna) |
| `emerald` | `light-dark(#218347, #56ca80)` | `#218347` | `#56ca80` | Botanical green (Google / Antigravity / Series 3) |
| `lime` | `light-dark(#4d7c0f, #a3e635)` | `#4d7c0f` | `#a3e635` | Electric chartreuse (Gemini Neon) |
| `forest` | `light-dark(#176b38, #34a853)` | `#176b38` | `#34a853` | Deep forest green (Gemini Carbon) |
| `mint` | `light-dark(#2f9a5c, #8fdcab)` | `#2f9a5c` | `#8fdcab` | Soft mint green (Gemini Hydrogen) |
| `cobalt` | `light-dark(#1d5aa8, #4b96ff)` | `#1d5aa8` | `#4b96ff` | Crisp blue (Muse Wonder Full / Series 4) |
| `sky-blue` | `light-dark(#236bbd, #5ea4ff)` | `#236bbd` | `#5ea4ff` | Open blue (Meta / Muse Spark) |
| `lavender` | `light-dark(#7951b4, #c9a2ff)` | `#7951b4` | `#c9a2ff` | Soft violet (OpenCode / Series 5) |
| `violet` | `light-dark(#6d55bd, #9b94ee)` | `#6d55bd` | `#9b94ee` | Deep indigo-violet (xAI / Grok) |
| `teal` | `light-dark(#157d83, #52cdd2)` | `#157d83` | `#52cdd2` | Cyan-teal (DeepSeek / Series 6) |
| `cyan` | `light-dark(#247b8c, #88d8e7)` | `#247b8c` | `#88d8e7` | Pale ice cyan (Pi) |
| `amber` | `light-dark(#8e701d, #f1d185)` | `#8e701d` | `#f1d185` | Warm gold (Cursor / Series 7; Z AI uses `#8e7318` / `#ecd36e`) |
| `rose` | `light-dark(#ab3f83, #ee86c4)` | `#ab3f83` | `#ee86c4` | Magenta-rose (Kimi / Series 8) |
| `olive` | `light-dark(#667d2e, #b7c984)` | `#667d2e` | `#b7c984` | Sage olive (Devin / Series 9; Reflection uses `#486d30` / `#a8cd79`) |
| `aqua` | `light-dark(#008c83, #00f5e7)` | `#008c83` | `#00f5e7` | Bright aqua (StepFun) |
| `sky` | `light-dark(#2d72a0, #73bff1)` | `#2d72a0` | `#73bff1` | Powder sky (InclusionAI) |
| `orchid` | `light-dark(#93549e, #da9de6)` | `#93549e` | `#da9de6` | Plum orchid (GitHub Copilot) |

**Neutral bucket colors:** `Unreported` = `light-dark(#625d57, #aaa39d)`, `Mixed` = `light-dark(#776253, #b9a89b)`, `Other` = `#77716c`, `Fallback` = `light-dark(#637082, #a4adb9)`.

---

## 2. Production CSS Starter for T3 Code `html_render`

Copy this directly into `<style>` and build components cleanly on top:

```css
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;450;500;550;600;700&display=swap');

:root {
  font-synthesis: none;
  font-family: 'DM Sans', var(--font-sans, system-ui, -apple-system, sans-serif);
  --slop-bg: var(--background, light-dark(#ffffff, #000000));
  --slop-surface: light-dark(#f8f6f3, #0d0b0a);
  --slop-hover: light-dark(#f1eeea, #141210);
  --slop-line: light-dark(#e8e4df, #1c1a18);
  --slop-line-2: light-dark(#ccc5be, #36312d);
  --slop-fg: light-dark(#20201e, #ffffff);
  --slop-fg-2: light-dark(#625d57, #aaa39d);
  --slop-fg-3: #77716c;
  --slop-accent: light-dark(#806047, #c5ac98);
  --slop-on-accent: light-dark(#ffffff, #000000);
  --slop-terracotta: light-dark(#ae5235, #df9477);
  --slop-chalk: light-dark(#303840, #f1f3f5);
  --slop-emerald: light-dark(#218347, #56ca80);
  --slop-cobalt: light-dark(#1d5aa8, #4b96ff);
  --slop-lavender: light-dark(#7951b4, #c9a2ff);
  --slop-teal: light-dark(#157d83, #52cdd2);
  --slop-amber: light-dark(#8e701d, #f1d185);
  --slop-rose: light-dark(#ab3f83, #ee86c4);
  --slop-olive: light-dark(#667d2e, #b7c984);
  --slop-neutral: #77716c;
}
* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; color: var(--slop-fg); font-family: inherit; }
button { color: inherit; cursor: pointer; background: none; border: 0; padding: 0; font: inherit; }

.slop-wrap { width: 100%; padding: 4px 2px 10px; }

/* Header & Underline Tabs */
.slop-head {
  display: flex; justify-content: space-between; align-items: baseline;
  gap: 12px 18px; flex-wrap: wrap; padding-bottom: 10px;
  border-bottom: 1px solid var(--slop-line);
}
.slop-title-group { display: flex; flex-wrap: wrap; align-items: baseline; gap: 4px 12px; }
.slop-title { margin: 0; font-size: 17px; font-weight: 550; letter-spacing: -0.02em; }
.slop-subtitle { color: var(--slop-fg-3); font-size: 11px; font-weight: 400; }
.slop-meta { color: var(--slop-fg-3); font-size: 11px; font-variant-numeric: tabular-nums; }

.slop-toolbar {
  display: flex; align-items: center; justify-content: space-between;
  flex-wrap: wrap; gap: 8px 20px; padding: 8px 0 6px;
}
.slop-tabs { display: flex; align-items: center; gap: 16px; }
.slop-tabs button {
  min-height: 28px; font-size: 12px; color: var(--slop-fg-2);
  border-bottom: 1.5px solid transparent; transition: color 140ms ease-out;
}
.slop-tabs button:hover { color: var(--slop-fg); }
.slop-tabs button[aria-selected="true"],
.slop-tabs button[aria-pressed="true"] {
  color: var(--slop-fg); border-bottom-color: var(--slop-accent);
}

/* Diverging Scoreboard */
.slop-balance-score {
  display: grid; grid-template-columns: 1fr 1fr 1fr;
  align-items: start; gap: 12px; margin: 14px 0 10px;
}
.slop-balance-score > div { display: flex; flex-direction: column; gap: 4px; }
.slop-balance-score > div:last-child { align-items: flex-end; text-align: right; }
.slop-balance-lead { align-items: center; text-align: center; }
.slop-balance-score span { font-size: 12px; }
.slop-balance-score strong {
  font-size: 34px; font-weight: 500; letter-spacing: -1px;
  font-variant-numeric: tabular-nums; line-height: 1.05;
}
.slop-balance-lead small { color: var(--slop-fg-3); font-size: 13px; letter-spacing: 0; margin-left: 3px; }
.slop-balance-lead span { color: var(--slop-fg-3); font-size: 11px; }

/* Chart Container + Ranking Split */
.slop-split { display: grid; grid-template-columns: minmax(0, 1fr) 264px; gap: 20px; align-items: center; padding: 10px 0; }
.slop-chart { position: relative; width: 100%; }
.slop-chart svg { display: block; width: 100%; height: 100%; }
.slop-chart text { font-family: inherit; }

/* Hairline Ranking Rows with 2px Micro-Bars */
.slop-rank-head {
  display: grid; grid-template-columns: minmax(0, 1fr) 48px 46px;
  gap: 8px; padding: 0 0 6px; font-size: 10px; color: var(--slop-fg-3);
}
.slop-rank-head > :not(:first-child) { text-align: right; }
.slop-rank-row {
  display: grid; grid-template-columns: 14px minmax(0, 1fr) 48px 46px;
  align-items: center; gap: 8px; width: 100%; min-height: 40px;
  border-top: 1px solid var(--slop-line); text-align: left;
  font-size: 11.5px; font-variant-numeric: tabular-nums;
}
.slop-rank-row:hover, .slop-rank-row.active { background: var(--slop-surface); }
.slop-rank-num { color: var(--slop-fg-3); font-size: 10px; }
.slop-rank-name {
  position: relative; display: flex; align-items: center; gap: 6px;
  min-width: 0; padding: 7px 0 10px; font-weight: 500;
}
.slop-rank-name > span { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.slop-rank-bar {
  position: absolute; left: 0; bottom: 2px; height: 2px;
  opacity: 0.65; pointer-events: none;
}
.slop-rank-val, .slop-rank-share { text-align: right; }
.slop-rank-share { color: var(--slop-fg-2); }
.slop-rank-share small { display: block; color: var(--slop-fg-3); font-size: 9px; margin-top: 2px; }

/* Borderless KPI Strip */
.slop-stats-label {
  display: flex; justify-content: space-between; flex-wrap: wrap; gap: 6px 12px;
  border-top: 1px solid var(--slop-line); padding-top: 10px; margin-top: 8px;
  font-size: 10px; color: var(--slop-fg-2);
}
.slop-stats-label span { color: var(--slop-fg-3); font-size: 9.5px; }
.slop-stats {
  display: grid; grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 14px; padding: 10px 0 6px;
}
.slop-stats > div { display: flex; flex-direction: column; gap: 5px; }
.slop-stats span { color: var(--slop-fg-3); font-size: 10px; }
.slop-stats strong { font-size: 17px; font-weight: 500; font-variant-numeric: tabular-nums; }

/* Footnote & Collapsible Methodology */
.slop-note { margin: 6px 0 0; color: var(--slop-fg-3); font-size: 10.5px; line-height: 1.55; }
.slop-method {
  margin-top: 10px; padding-top: 10px;
  border-top: 1px solid var(--slop-line); font-size: 11px; color: var(--slop-fg-2);
}
.slop-method summary { cursor: pointer; color: var(--slop-fg-2); }
.slop-method summary:hover { color: var(--slop-fg); }
.slop-method-body { margin-top: 8px; line-height: 1.6; color: var(--slop-fg-3); }

/* Floating Tooltip */
.slop-tooltip {
  position: absolute; z-index: 5; pointer-events: none;
  background: var(--slop-surface); border: 1px solid var(--slop-line-2);
  border-radius: 8px; padding: 12px 14px; width: 240px; font-size: 11.5px;
}
.slop-tooltip.pinned { pointer-events: auto; }

@media (max-width: 560px) {
  .slop-split { grid-template-columns: 1fr; }
  .slop-balance-score strong { font-size: 26px; }
  .slop-stats { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
```

---

## 3. SVG & JS Pattern Recipes

### A. Tonal Opacity Ramp & Haloed Value Labels (Bars)

```js
// Ordered sub-tier opacity ramp (0.62 -> 1.00)
const tierOpacity = (idx, total) => total <= 1 ? 1 : 0.62 + 0.38 * (idx / (total - 1));

// Bar value label de-collision: stack vertically if horizontal boxes overlap
const placed = [];
function placeBarLabel(centerX, barTopY, text, plotLeft, plotRight, fontPx = 11) {
  const w = text.length * 6.4;
  const x = Math.max(plotLeft + w / 2, Math.min(plotRight - w / 2, centerX));
  let y = barTopY - 8;
  while (placed.some(p => Math.abs(p.x - x) < (p.w + w) / 2 + 4 && Math.abs(p.y - y) < 16)) {
    y -= 16;
  }
  placed.push({ x, y, w });
  // Draw tick only when displaced upward: y < barTopY - 10
  return { x, y, needsLeader: y < barTopY - 10 };
}
```

SVG text halo so labels cross lines or dots cleanly:
```xml
<text x="120" y="42" text-anchor="middle" font-size="11"
      fill="var(--slop-fg)" stroke="var(--slop-bg)" stroke-width="3"
      paint-order="stroke" style="font-variant-numeric: tabular-nums;">$22.2k</text>
```

### B. Scatter Right-Edge Label De-Collision + Pareto Frontier

```js
// Sort rightmost points by Y top-to-bottom and enforce >= 24px vertical gap
function placeRightEdgeLabels(items, yScale, topPad = 18, bottomY = 260, minGap = 24) {
  const labels = items
    .map(item => ({ item, y: yScale(item.yVal), ly: 0 }))
    .sort((a, b) => a.y - b.y);
  let prev = topPad - minGap;
  for (const row of labels) {
    row.ly = Math.max(row.y, prev + minGap);
    prev = row.ly;
  }
  if (prev > bottomY) {
    const shift = prev - bottomY;
    for (const row of labels) row.ly -= shift;
  }
  return labels;
}
```
- Leader curve from dot `(x, y)` to label gutter `rightX`:
  `d="M ${x + 6} ${y} L ${rightX + 14} ${ly} L ${rightX + 18} ${ly}"` with `stroke="seriesColor" stroke-width="0.75" opacity="0.22" fill="none"`.
- Pareto frontier path:
  `stroke="var(--slop-fg)" stroke-width="2.5" stroke-dasharray="6 5" opacity="0.95" fill="none"`. Dim non-Pareto points/paths to `opacity="0.15"`.

### C. Diverging Balance Chart (`<clipPath>` Split)

```xml
<defs>
  <clipPath id="bal-pos"><rect x="44" y="28" width="660" height="106" /></clipPath>
  <clipPath id="bal-neg"><rect x="44" y="134" width="660" height="106" /></clipPath>
</defs>
<!-- Zero baseline -->
<line x1="44" x2="704" y1="134" y2="134" stroke="var(--slop-fg-3)" stroke-width="1" />
<!-- Positive half (Hero Terracotta) -->
<g clip-path="url(#bal-pos)">
  <path d="M44,220 ... L704,134 L44,134 Z" fill="var(--slop-terracotta)" fill-opacity="0.10" />
  <path d="M44,220 ..." fill="none" stroke="var(--slop-terracotta)" stroke-width="2.5" stroke-linejoin="round" />
</g>
<!-- Negative half (Stark Chalk Foil) -->
<g clip-path="url(#bal-neg)">
  <path d="M44,220 ... L704,134 L44,134 Z" fill="var(--slop-chalk)" fill-opacity="0.10" />
  <path d="M44,220 ..." fill="none" stroke="var(--slop-chalk)" stroke-width="2.5" stroke-linejoin="round" />
</g>
```

### D. 100% Stacked Area Chart

- Gridlines at `0%, 25%, 50%, 75%, 100%` (`stroke="var(--slop-line)" stroke-dasharray="3 5"`).
- Each stratum `<path>` runs forward along `upper[t]` and backward along `lower[t]`, closed with `Z`:
  `fill="seriesColor" fill-opacity="0.78" stroke="var(--slop-bg)" stroke-width="0.6"`.
- When hovering or pinning a series row in the adjacent ranking panel, set unfocused bands to `fill-opacity="0.13"`.

### E. Compact Value Formatters

```js
const fmtCompact = n => Intl.NumberFormat('en-US', { notation: 'compact', maximumFractionDigits: 1 }).format(n);
const fmtShare = frac => (frac > 0 && frac < 0.001) ? '<0.1%' : `${(frac * 100).toFixed(1)}%`;
const fmtCost = n => {
  if (n >= 1000) return `$${(n / 1000).toFixed(1).replace(/\.0$/, '')}k`;
  return '$' + n.toLocaleString('en-US', {
    minimumFractionDigits: n < 10 ? 2 : 0,
    maximumFractionDigits: n < 1 ? 3 : 2,
  });
};
const fmtMult = (val, base) => base ? `${(val / base).toLocaleString('en-US', { maximumSignificantDigits: 3 })}×` : '—';
```
