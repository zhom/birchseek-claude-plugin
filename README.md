# BirchSeek plugin for Claude Code

This plugin connects [BirchSeek](https://birchseek.com) to Claude Code. It adds:

- the BirchSeek MCP server (`https://api.birchseek.com/v1/mcp`)
- a skill that tells Claude how to run an article from topic to publish: the `next_action` loop, the four gates, credits and the quality bar

## Install

In Claude Code:

```
/plugin marketplace add zhom/birchseek-claude-plugin
/plugin install birchseek@birchseek
```

Or in your shell:

```sh
claude plugin marketplace add zhom/birchseek-claude-plugin
claude plugin install birchseek@birchseek
```

Then run `/mcp`, select `birchseek` and sign in. BirchSeek opens in your browser. Choose the scopes and click **Allow**.

## Check it

Ask Claude: "List my BirchSeek projects." Claude calls `list_projects` and shows your projects.

## Use an API token

The plugin signs in with OAuth. To use a `bsk_mcp_` API token, do not install the plugin. Add the server by hand:

```sh
claude mcp add --transport http birchseek https://api.birchseek.com/v1/mcp \
  --header "Authorization: Bearer $BIRCHSEEK_MCP_TOKEN"
```

## Docs

- [Claude Code setup](https://birchseek.com/docs/mcp-claude-code/)
- [Safe agentic publishing](https://birchseek.com/docs/safe-agentic-publishing/)
- [MCP server reference](https://birchseek.com/docs/mcp/)

## Update

```
/plugin marketplace update birchseek
```

## License

MIT
