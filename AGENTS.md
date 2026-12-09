# Slopalytics skill — agent working guide

This repo holds one agent skill, `slopalytics`: the editorial
black-and-terracotta visualization style modeled after slopalytics.com.
Unofficial community skill; inspired by slopalytics.com by Theo / T3 Code,
not affiliated with or endorsed by them.

## Canonical path

Edit only the canonical copy. Everything else is a symlink to it.

- Canonical: `skills/slopalytics/` (`SKILL.md` + `references/tokens-and-components.md`)
- Workspace discovery symlinks committed in this repo:
  - `.agents/skills/slopalytics` — Codex, Muse, Antigravity/agy, Cursor
  - `.claude/skills/slopalytics` — Claude Code
  - `.cursor/skills/slopalytics` — Cursor
  - `.opencode/skills/slopalytics` — OpenCode

## Working independently per agent

Each agent works from its own checkout or copy. Do not edit another
agent's installed skill root directly (for example `~/.claude/skills/`,
`~/.codex/skills/`, `~/.gemini/skills/`, `~/.agents/skills/`); those are
install targets. Change the canonical `skills/slopalytics/` here, commit,
then re-install or re-link on the target machine.

Per-agent install (user level, from a clone of this repo):

| Agent | User skill root | Workspace skill root |
|---|---|---|
| Muse / Codex / agy / generic | `~/.agents/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex (legacy root) | `~/.codex/skills/` | `.codex/skills/` |
| Antigravity / agy (Gemini) | `~/.gemini/skills/` | `.gemini/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` |

Symlink preferred so one canonical copy serves every agent:

```bash
ln -s "$PWD/skills/slopalytics" ~/.agents/skills/slopalytics
ln -s "$PWD/skills/slopalytics" ~/.claude/skills/slopalytics
ln -s "$PWD/skills/slopalytics" ~/.gemini/skills/slopalytics
```

## Using the skill

Follow `skills/slopalytics/SKILL.md`. Pick Mode A (T3 Code inline
`html_preview`/`html_render`) when those tools exist in your host, else
Mode B (standalone `.html` file). In this repo's own workspace, agents
that scan `.agents/skills/` discover the skill automatically; in other
workspaces, install it to a root from the table above first.

Triggers: "slopalytics", "slopolitic", "slop", black-and-orange chart or
dashboard, token/cost economics, benchmark comparisons, ranked charts
without card clutter.

## Testing in any agent (agy example)

The prompt below works in every supported agent (Claude Code, Codex,
Antigravity/agy, Cursor, OpenCode, Muse in T3 Code). Verified
end-to-end with `agy`:

```bash
agy -p "Use the slopalytics skill. Create a standalone HTML file named spend.html in the current directory: a slopalytics-style chart of monthly AI subscription spend, Jan-Jun: Claude \$20, Codex \$20, Cursor \$20, OpenCode \$0, Gemini \$0, total \$300. Label every number on the graph."
```

Pass criteria: output file uses DM Sans, `--slop-terracotta` vs
`--slop-chalk` pairing with the exact `light-dark()` hex pairs from
`references/tokens-and-components.md`, 1px hairlines, direct labels, and
no outer card. A generic chart without those tokens means the skill was
not loaded.
