# slopalytics skill

Design and render clean, data-dense, editorial black-and-terracotta
visualizations modeled after [slopalytics.com](https://slopalytics.com/).

**Works with all major coding agents** — Claude Code, Codex,
Antigravity (`agy`), Cursor, OpenCode, Muse in T3 Code, and any
other Agent Skills-compatible agent. One canonical copy in
`skills/slopalytics/` serves every agent: install it once (see
[Install per agent](#install-per-agent)), then just ask for a
"slopalytics" chart. In T3 Code it renders inline via
`html_preview`/`html_render`; everywhere else it writes a standalone
HTML file with the same tokens and chart grammar.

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

## Test it in any agent

The same prompt works in every supported agent. In Claude Code, Codex,
Cursor, or OpenCode, install the skill first (above), then paste the
prompt into a session. With the Antigravity CLI (`agy`), run it
headlessly:

```bash
agy -p "Use the slopalytics skill. Create a standalone HTML file named spend.html in the current directory: a slopalytics-style chart of monthly AI subscription spend, Jan-Jun: Claude \$20, Codex \$20, Cursor \$20, OpenCode \$0, Gemini \$0, total \$300. Label every number on the graph."
```

Verified end-to-end with `agy` (workspace `.agents/skills/` discovery,
Mode B standalone output). Success in any agent looks like DM Sans,
terracotta vs chalk with the exact `light-dark()` hex pairs, 1px
hairlines, direct on-chart labels, and no outer card.

## Status

MIT licensed.
