# IMABIRD for Claude Code

Edit short-form videos in [IMABIRD](https://www.imabird.productions) from Claude Code. The plugin connects Claude to the IMABIRD Agent MCP and adds a skill for editing Cuts.

## Install

Create a key with **Agent MCP** access at https://www.imabird.productions/api. The key is shown once.

```bash
claude plugin marketplace add IMABIRDproductions/imabird-plugin
claude plugin install imabird@imabird
```

Enter the key when asked, or later with `/plugin configure imabird@imabird`.

## Contents

- `.mcp.json`: the IMABIRD Agent MCP at `https://www.imabird.productions/agent/mcp`
- `skills/imabird/SKILL.md`: how to edit a Cut through it

## Privacy

https://www.imabird.productions/privacy
