# Releasebird for AI agents

Connects your AI agent to [Releasebird](https://www.releasebird.com): answer support conversations, write release notes and help articles, and review ideas and feedback.

It consists of the hosted MCP server `https://mcp.releasebird.com` and four skills (`support-inbox`, `release-notes`, `help-articles`, `product-feedback`). You sign in with your Releasebird account in the browser; there is no API key to copy.

## Set up

**Claude Code**

```sh
claude plugin marketplace add bxt-team/releasebird-agents
claude plugin install releasebird@releasebird
```

Then run `/mcp` in Claude Code, select `releasebird` and choose *Authenticate*.

**Codex**

```sh
codex plugin marketplace add bxt-team/releasebird-agents
codex plugin add releasebird@releasebird
codex mcp login releasebird
```

**Devin CLI**

```sh
devin plugins install "bxt-team/releasebird-agents#releasebird"
devin mcp login releasebird
```

**Cursor**

```sh
git clone https://github.com/bxt-team/releasebird-agents.git
mkdir -p ~/.cursor/plugins/local
cp -R releasebird-agents/releasebird ~/.cursor/plugins/local/releasebird
```

Reload the window and sign in to `releasebird` in the MCP settings.

**Claude, ChatGPT, Grok, VS Code, Muse and others:** add `https://mcp.releasebird.com` as a custom connector or MCP server (Streamable HTTP, OAuth). Step-by-step instructions: [releasebird.com/mcp](https://www.releasebird.com/mcp).

## What an agent may do

You choose the workspace and the permissions when you connect.

- **On by default:** read, save drafts, write internal notes, add private ideas.
- **Only if you tick it:** send replies to customers, publish release notes or help articles.
- **Never:** delete anything.

Disconnect at any time in Releasebird under *Settings → API Keys*.

## Support

[releasebird.com/contact](https://www.releasebird.com/contact)
