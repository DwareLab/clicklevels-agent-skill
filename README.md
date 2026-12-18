# Click Levels skill for AI agents

A skill that teaches your AI agent to work well in a [Click Levels](https://clicklevels.com) CRM through its
MCP server: where to start, the built-in building blocks (menus, forms, booking, popups) instead of hand-made copies,
drafts and tests before anything goes live, and when to ask you before it sends messages or moves money.

You need the Click Levels MCP server connected first: in the CRM, use **Connect your AI** (or see
[MCP server](https://docs.clicklevels.com/docs/api/mcp)). The skill adds know-how; the server does the work.

## Install

### Claude Code

```text
/plugin marketplace add DwareLab/clicklevels-agent-skill
/plugin install click-levels@clicklevels
```

Or copy `skills/click-levels` into `~/.claude/skills/` (every project) or `.claude/skills/` (one project).

### Claude (desktop and web)

Download this repository as a ZIP, unzip it, then zip just the `skills/click-levels` folder and upload it in Claude's
settings, under Skills.

### Cursor, Codex, OpenCode and other agents

```bash
npx skills add DwareLab/clicklevels-agent-skill -g
```

Pick your agent when it asks (`-a <agent>` picks it for you). It needs Node.js 22.20 or later.

## What's inside

- `skills/click-levels/SKILL.md`: the essentials, loaded when you work in the CRM.
- `skills/click-levels/references/`: connecting, sites and funnels, workflows, agency work and common recipes, read when
  needed.

## Updates

The skill follows the MCP server. Claude Code updates it with `/plugin marketplace update clicklevels`; with
`npx skills`, run `npx skills update`.

## License

MIT: see [LICENSE](LICENSE).
