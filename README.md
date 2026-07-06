# Ozma Agent Plugin

Open-source plugin for **Cursor Marketplace** and **Claude Code plugin directory**.

Bundled assets:
- Remote MCP server (`https://mcp.ozma.app/mcp`)
- Agent rule (`rules/ozma-agent.mdc`)
- Skill (`skills/ozma/SKILL.md`)
- Slash command `/ozma` (`commands/ozma.md`)

## Cursor Marketplace

1. Test locally: copy this folder to `~/.cursor/plugins/local/ozma/` and reload Cursor.
2. Publish: open-source repo on GitHub, submit at https://cursor.com/marketplace/publish

## Claude Code

```text
/plugin marketplace add swerve-hoe/ozma-agent-plugin
/plugin install ozma@ozma-agent-plugin
```

## Sync to public repo

```bash
./scripts/sync-agent-plugin.sh
```

## License

MIT
