# IMABIRD plugin

Edit short-form videos in [IMABIRD](https://www.imabird.productions) from Claude Code, Codex or ChatGPT. The plugin connects your agent to the IMABIRD Agent MCP and adds a skill for editing Cuts.

## API key

Create a key with **Agent MCP** access at https://www.imabird.productions/api. The key is shown once.

## Claude Code

```bash
claude plugin marketplace add IMABIRDproductions/imabird-plugin
claude plugin install imabird@imabird
```

Enter the key when asked, or later with `/plugin configure imabird@imabird`.

## Codex

```bash
codex plugin marketplace add IMABIRDproductions/imabird-plugin
```

Install **IMABIRD** from the Plugins directory and enter the key in its connection setup.

## Contents

- `claude/`: the Claude Code plugin (manifest, `.mcp.json` and skill). `.claude-plugin/marketplace.json` points to it.
- `plugin.json`, `mcp.json`, `.agents/plugins/marketplace.json`: Codex and ChatGPT manifest, MCP server and marketplace
- `skills/imabird/SKILL.md`: how to edit a Cut through the IMABIRD Agent MCP. `claude/skills/imabird/SKILL.md` is the same file for Claude Code; change both together.
