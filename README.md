# @weiseer/regulatory-deadline-mcp

> FinCEN/SEC/EU AI Act/GDPR deadline tracker for AI agents. stdio MCP server.

Part of [weiseer](https://github.com/weiseer) — AI-agent-native cached oracles.

## Install

```bash
npm install -g @weiseer/regulatory-deadline-mcp
```

## Use with Claude Desktop / Cursor / Cline / Continue / Windsurf

```json
{
  "mcpServers": {
    "regulatory-deadline": {
      "command": "npx",
      "args": ["-y", "@weiseer/regulatory-deadline-mcp"]
    }
  }
}
```

## Why use this instead of your agent doing it itself

The DIY cost in token-spend, latency, and rate-limit risk is 100-1500x our cost. See the [weiseer organization README](https://github.com/weiseer/.github) for the economic argument.

## Environment

- `REG_URL` — override remote snapshot URL
- `REG_LOCAL_ONLY=1` — skip remote fetch

## License

Apache-2.0
