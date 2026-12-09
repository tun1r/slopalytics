---
name: slopalytics
description: Design and render clean, data-dense, editorial black-and-terracotta/orange visualizations modeled after slopalytics.com (by Theo / T3 Code) for inline chat rendering (T3 Code html_preview/html_render when available) and standalone HTML files in any agent. Use whenever asked for a "slopalytics", "slopolitic", "slop", black-and-orange, or clean minimal chart/dashboard, or for visualizing token/cost economics, model/harness benchmarks, weight/health trends, technical commit/architecture explainers, or ranked comparisons across any domain without card clutter.
---

# Slopalytics Visualization System

Distill [slopalytics.com](https://slopalytics.com/) into a general-purpose visualization craft for any host across **any** domain: token & subscription economics, system/model benchmarks, health & weight series, commit/architecture explainers, and large-scale review or behavioral breakdowns.

> Unofficial community skill. Inspired by slopalytics.com by Theo / T3 Code; not affiliated with or endorsed by them.

**Core ethos:** Pure obsidian (`#000000`) or warm paper (`#fcfcfc`/`#ffffff`) canvas, warm stone neutrals, burnt terracotta/orange as the primary data hero, crisp chalk/steel as the high-contrast foil, `1px` hairlines instead of nested card boxes, `DM Sans` + `tabular-nums`, and direct on-chart labeling. Never overfit examples or labels to AI benchmarks when the user's data is about health, finances, codebase commits, or product reviews.

---

## 1. Host Rendering Contract

Pick the mode that matches the host you are running in. The tokens and chart grammar below are identical in both modes.

**Mode A — Inline (T3 Code `html_preview` / `html_render` available):** Follow T3 Code's inline HTML rendering rules strictly unless the user explicitly asks for a standalone saved webpage or `.png`:

1. **Transparent outer canvas:** Leave `html`, `body`, and the outermost wrapper (`<main class="slop-wrap">`) with **no** `background`, **no** outer card border, **no** drop shadow, and **no** marketing banner. T3 Code renders directly on `--background` (`#000000` dark, `#fcfcfc` light).
2. **Fluid thread width & zero viewport units:** Desktop frame width is `728px` (mobile `~360px`). Use fluid widths (`width: 100%`) with modest margins (`margin: 0` or `padding: 0 2px`, max prose width `72ch`). **Never** use `vh` units or `height: 100%` on `html` or `body`.
3. **Explicit chart heights:** Give SVG charts and plot containers fixed pixel heights (`height: 280px`–`380px`, explicit `viewBox`) so layout never collapses or loops. Let document flow set overall `contentHeight`.
4. **Adaptive dual-theme tokens:** Use CSS `light-dark(lightHex, darkHex)` (supported natively by T3's `color-scheme`) so every graphic looks razor-sharp in both dark and light T3 themes without duplicating stylesheets.
5. **Workflow:** Always inspect with `html_preview` (`width: 728`) -> read the rendered PNG -> refine -> call `html_render` with the exact `contentHeight` returned by the final `html_preview`. Check `appearance: "light"` too when publishing complex multi-hue palettes.

**Mode B — Standalone HTML file (any other agent: Claude Code, Codex, Antigravity/agy, Cursor, OpenCode):** Write one self-contained `.html` file with `<!doctype html>`, `<meta name="color-scheme" content="light dark">`, and the same tokens from §2. Differences from Mode A: `body` may use `background: var(--slop-bg)` with a centered `max-width: 728px` wrapper and `padding: 24px 16px` (still no outer card, border, or shadow around the whole graphic), and verification is opening the file in a browser or screenshotting it at `728px` instead of `html_preview`. Explicit chart heights, hairlines, direct labels, and the two-pass checklist in §6 still apply unchanged.

---

## 2. Canonical CSS Tokens & Reset

Include Google Fonts `DM Sans` (`400;450;500;550;600;700`) with `var(--font-sans)` fallback, `font-synthesis: none`, and `tabular-nums` on every numeric element.

```css
/* Include in <head> or top of <style> */
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;450;500;550;600;700&display=swap');

:root {
  font-synthesis: none;
  font-family: 'DM Sans', var(--font-sans, system-ui, -apple-system, sans-serif);

  /* Surfaces & Hairlines (never paint html/body with --slop-bg) */
  --slop-bg: var(--background, light-dark(#ffffff, #000000));
  --slop-surface: light-dark(#f8f6f3, #0d0b0a);   /* floating tooltips, popovers, subtle hover */
  --slop-hover: light-dark(#f1eeea, #141210);     /* row hover wash, active bar column */
  --slop-line: light-dark(#e8e4df, #1c1a18);      /* 1px dividers & dotted gridlines */
  --slop-line-2: light-dark(#ccc5be, #36312d);    /* axis baselines, floating borders, section rules */

  /* Warm Ink Hierarchy */
  --slop-fg: light-dark(#20201e, #ffffff);        /* primary headings, strong KPI values */
  --slop-fg-2: light-dark(#625d57, #aaa39d);      /* subtitles, axis titles, secondary values */
  --slop-fg-3: #77716c;                           /* axis ticks, dates, footnotes, rank numbers */

  /* UI Chrome Accent (tabs, active rules, checkboxes, links — NOT chart hero orange) */
  --slop-accent: light-dark(#806047, #c5ac98);
  --slop-on-accent: light-dark(#ffffff, #000000);

  /* Core Adaptive Data Hues */
  --slop-terracotta: light-dark(#ae5235, #df9477); /* Hero Primary (Series 1 / Entity A) */
  --slop-ember:      light-dark(#903e2b, #cc785c); /* Deep Terracotta (Series 1b / Peak) */
  --slop-clay:       light-dark(#bd6948, #f0b99f); /* Soft Peach-Rust */
  --slop-tangerine:  light-dark(#b85212, #ff8b45); /* Sharp Orange Highlight */
  --slop-chalk:      light-dark(#303840, #f1f3f5); /* Stark Neutral Contrast Foil (Series 2 / B) */
  --slop-silver:     light-dark(#586878, #c5cbd3); /* Secondary Steel */
  --slop-emerald:    light-dark(#218347, #56ca80); /* Positive / Series 3 */
  --slop-lime:       light-dark(#4d7c0f, #a3e635); /* High-Signal Green */
  --slop-cobalt:     light-dark(#1d5aa8, #4b96ff); /* Series 4 */
  --slop-lavender:   light-dark(#7951b4, #c9a2ff); /* Series 5 */
  --slop-teal:       light-dark(#157d83, #52cdd2); /* Series 6 */
  --slop-amber:      light-dark(#8e701d, #f1d185); /* Series 7 / Caution */
  --slop-rose:       light-dark(#ab3f83, #ee86c4); /* Series 8 */
  --slop-olive:      light-dark(#667d2e, #b7c984); /* Series 9 */
  --slop-neutral:    #77716c;                      /* Other / Baseline / Unassigned */
}
```

For the full 20-hue adaptive table (including `sienna`, `pewter`, `slate`, `forest`, `mint`, `violet`, `cyan`, `aqua`, `sky`, `orchid`, `warm-ash`, `taupe`), read [references/tokens-and-components.md](references/tokens-and-components.md).

---

## 3. Color Assignment Rules (Zero Rainbow Clutter)

Choose color roles from data structure, never randomly:
1. **Single series / hero focus:** Use `--slop-terracotta` (or `--slop-ember` / `--slop-tangerine` for peak emphasis) against neutral `--slop-line` hairlines.
2. **Head-to-head comparison (A vs B):** Always pair **Terracotta** (`--slop-terracotta`) vs **Chalk/Steel** (`--slop-chalk`) — warm burnt orange vs stark monochrome white/charcoal is Slopalytics' signature visual tension.
3. **Sub-tiers or ordered intensity within one entity** (e.g., reasoning levels, time buckets, percentiles, `L/M/H/X/Mx` or `Q1–Q4`): Keep **one hue** and vary opacity monotonically using `opacity = 0.62 + 0.38 * (index / (count - 1))`.
4. **3–10 distinct categories:** Assign in strict Slopalytics order:
   `terracotta` → `chalk` → `emerald` → `cobalt` → `lavender` → `teal` → `amber` → `rose` → `olive` → `neutral (#77716c)`.
   Collapse long tails past 8 items into `Other` (`#77716c`).
5. **UI chrome stays neutral:** Active tab underlines, checkboxes, and links use `--slop-accent` (`#c5ac98` / `#806047`), reserving bright data colors purely for chart marks and active series names.

---

## 4. Chart & Layout Grammar (Choose the Right Form)

Pick the form that answers the question directly. Never invent fake controls or empty card grids.

| Data Shape / User Question | Slopalytics Form | Essential Anatomy |
|---|---|---|
| **2-variable tradeoff / efficiency** (cost vs quality, speed vs accuracy, calories vs volume) | **Connected Scatter + Optional Pareto Line** | Log or linear X-axis, linear Y-axis, horizontal dotted gridlines (`2 6`), connected effort/tier polylines (`stroke-width: 2.25`), Pareto frontier (`stroke: var(--slop-fg); stroke-dasharray: 6 5;`), direct de-collided right-edge labels (`minGap: 24px`) with `0.22`-opacity leaders. |
| **Grouped / tiered magnitude comparison** (providers, retrieval modes, monthly costs, token buckets) | **Tonal Bar Chart** | Rounded-top bars (`rx="4"`), `0.62 → 1.0` opacity ramp across sub-bars, direct tabular value labels above bars with `stroke: var(--slop-bg); stroke-width: 3; paint-order: stroke;` halo + vertical collision-avoidant leader ticks (`0.3` opacity). |
| **A vs B share shift over time** (Codex vs Claude, plan A vs plan B, margin vs cost) | **Diverging Zero-Baseline Balance Chart** | 3-column giant `38px` (`letter-spacing: -1px`, `tabular-nums`) scoreboard above SVG; solid `var(--slop-fg-3)` zero line (`Even`); dual `<clipPath>` positive (Terracotta `fill-opacity: 0.10`) and negative (Chalk `fill-opacity: 0.10`) areas; `2.5px` stroke; `A leads ↑` / `↓ B leads` edge cues. |
| **100% composition + ranking + summary metrics** (token/usage mix, spend breakdown, review sentiment) | **Stacked Area + Hairline Ranking Panel + KPI Strip** | Left: 100% stacked SVG bands (`fill-opacity: 0.78`, `0.6px var(--slop-bg)` dividers, `0.13` dim on unfocused bands). Right: hairline ranking rows (`1px solid var(--slop-line)`) with a `2px` `0.65`-opacity proportional underline bar inside the name cell + value + `pp` delta. Bottom: borderless 4-to-8 column KPI strip (`10px` label / `17px` bold value). |
| **Multi-item min–max spread or narrow (`360px`) view** | **Range / Dumbbell Dot-Plot** | Horizontal `1px` `--slop-line-2` tracks, `2px` `0.45`-opacity range span, `10px` circular dots (`box-shadow: 0 0 0 1.5px var(--slop-bg)`), expandable inline detail breakdown. |
| **Chronological single metric** (morning weight, daily spend, latency over runs) | **Direct-Labeled Trend Line** | Strictly chronological left-to-right X-axis, `2.5px` `--slop-terracotta` line with subtle `0.08` area wash, `r=3.5` haloed dots, **every key point or peak labeled directly** with `paint-order: stroke` halo (when the user asks to *"label the numbers on the graph"*). |
| **Stages, commits, or system/agent pipeline** (OV Versioning, Atlas Walk, data flow) | **Hairline Technical Diagram** | Zero-glow sharp/8px-radius nodes on `--slop-surface` with `1px solid var(--slop-line-2)`, `--slop-terracotta` primary flow arrows, `--slop-silver` secondary/fallback paths, concise monospace/tabular step stats, plus expandable `<details>` deep-dive specs so both overview and technical detail stay intact. |
| **Qualitative + quantitative audit** (benchmarks, architecture tradeoffs, review themes) | **Hairline Table + Methodology Drawer** | `border-top: 1px solid var(--slop-line)` rows (no zebra boxes), right-aligned `tabular-nums` numeric columns, `×` ratio column where comparing baseline vs target, collapsed `<details>` methodology/query footnote at bottom. |

---

## 5. Typography, Micro-UI & Interaction Discipline

- **Strict visual restraint:** No outer boxes, no pill badges on headings, no `ALL CAPS` kickers above titles (`H2` starts immediately at `16px`–`18px` `font-weight: 500`, sentence case).
- **Gridlines:** Horizontal-only dashed lines (`stroke: var(--slop-line); stroke-dasharray: 2 6` or `3 5`). **Never** draw vertical gridlines (except an interactive hover crosshair `stroke: var(--slop-fg-3); stroke-dasharray: 3 4`).
- **Number formatting:** Always apply `font-variant-numeric: tabular-nums`. Compact format rules:
  - Currency: `$0.044` (`< $1`, 3 decimals), `$3.80` (`>= $1`, 2 decimals), `$22.2k` (`>= 1000` compact)
  - Counts: `41k`, `3.1M`, `1.2B` (`1` decimal compact)
  - Shares & deltas: `<0.1%`, `61.4%`, `+52.8pp`, `2.4×`
  - Duration: `306.9s`, `4m 12s`, `1h 18m`
- **Controls (only add when interactive switching helps):**
  - Mode/range tabs: flat text buttons (`11px`–`12px`), `border-bottom: 2px solid var(--slop-accent)` when active, no pill fills.
  - Filters/toggles: `12×12px` square checkbox (`border-radius: 3px`) filling with `--slop-accent` + `--slop-on-accent` check, OR strikethrough toggle (`text-decoration: line-through` when excluded).
  - Tooltips & comparisons: floating `--slop-surface` box (`border: 1px solid var(--slop-line-2); border-radius: 8px; padding: 14px 16px`). Support click-to-pin + hover comparison table (`Selected | Hovered | Multiplier`), plus `Escape` to reset.
- **Responsive (`<= 560px`):** Stack side-by-side panels (`chart + ranking`), shrink scoreboard numbers (`38px -> 28px`), wrap KPI strip from `4`/`8` columns down to `2` columns so narrow mobile frames stay readable.

---

## 6. Two-Pass Verification Checklist

Before calling `html_render` (Mode A) or handing off the file (Mode B), inspect the rendered result at `width: 728` — the `html_preview` PNG in Mode A, or the opened/screenshotted HTML file in Mode B:
1. **Canvas check:** Zero outer background, zero outer border, zero scrollbars or `vh` clipping.
2. **Hierarchy check (at 50% zoom):** One unmistakable entry point (headline + biggest chart or scoreboard), clean `1px` hairlines, restrained accent usage.
3. **Legibility check:** Zero colliding bar values, clipped right-edge labels, overlapping date ticks, or illegible contrast in dark mode (and light mode when using custom colors).
4. **Console check:** Zero JS runtime errors or missing SVG attributes.

If any flaw appears, edit and re-inspect before calling `html_render(title, height=contentHeight)` in Mode A, or before handing off the standalone file in Mode B.

---

## Reference

- Complete palette hex table (all 20 adaptive hues), copy-paste CSS starter, SVG chart templates, label de-collision JS, and compact formatters: [references/tokens-and-components.md](references/tokens-and-components.md)
