# slopalytics skill

Design and render clean, data-dense, editorial black-and-terracotta
visualizations modeled after [slopalytics.com](https://slopalytics.com/),
for inline chat rendering (T3 Code `html_preview`/`html_render` when
available) and standalone HTML files in any agent.

Unofficial community skill. Inspired by slopalytics.com by Theo / T3 Code;
not affiliated with or endorsed by them.

## What it contains

- `skills/slopalytics/SKILL.md` — triggers, host rendering contract
  (Mode A inline / Mode B standalone), color-assignment rules, chart
  grammar for seven forms (Pareto scatter, tonal bars, diverging balance
  chart, stacked area + ranking panel, dumbbell plot, direct-labeled
  trend line, hairline technical diagram), typography and micro-UI
  discipline, two-pass verification checklist.
- `skills/slopalytics/references/tokens-and-components.md` — full
  adaptive `light-dark()` palette (20 hues), copy-paste CSS starter,
  SVG/JS recipes for label de-collision, Pareto frontier, diverging and
  stacked charts, and compact number formatters.

## Install per agent

Canonical copy: `skills/slopalytics/`. Symlink it into your agent's
skill root so one copy serves every agent. See `AGENTS.md` for the full
table of user and workspace roots (`.agents/skills`, `.claude/skills`,
`.codex/skills`, `.gemini/skills`, `.cursor/skills`,
`~/.config/opencode/skills`). Workspace symlinks for `.agents`,
`.claude`, `.cursor`, and `.opencode` are committed in this repo.

## Test with agy (Antigravity CLI)

```bash
agy -p "Use the slopalytics skill. Create a standalone HTML file named spend.html in the current directory: a slopalytics-style chart of monthly AI subscription spend, Jan-Jun: Claude \$20, Codex \$20, Cursor \$20, OpenCode \$0, Gemini \$0, total \$300. Label every number on the graph."
```

Success looks like DM Sans, terracotta vs chalk with the exact
`light-dark()` hex pairs, 1px hairlines, direct on-chart labels, and no
outer card.

## Status

Private repo for now. MIT licensed; flip to public when ready.
