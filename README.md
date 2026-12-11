# mobileappdesign for Claude Code

Official Claude Code plugin for [mobileappdesign](https://www.mobileappdesign.io). Your agent searches 170,000+ real iOS app screens and looks at the actual screenshots while it builds.

## Install

1. Create a Pro API key at https://www.mobileappdesign.io/mcp
2. Add it to your shell profile:

```bash
export MOBILEAPPDESIGN_API_KEY="mad_..."
```

3. In Claude Code:

```
/plugin marketplace add Saurabhwashere/mobileappdesign-claude-plugin
/plugin install mobileappdesign@mobileappdesign
```

## What you get

- The `mobileappdesign` MCP server (search apps, flows and screens, view screenshots).
- The `mobile-design-reference` skill, which tells Claude to check real apps before it builds a mobile screen.
