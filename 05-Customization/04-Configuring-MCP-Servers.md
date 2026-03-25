# Configuring MCP Servers

> [!tip] Layer 5 — Customization
> This is the hands-on companion to [[01-What-Are-MCP-Servers]]. Here you will open your configuration file, understand its structure, and add your first MCP server.

## Where the Configuration Lives

Codex CLI reads MCP server configuration from a TOML file at:

```
~/.codex/config.toml
```

This file lives in your home directory and applies to all your projects. For project-specific configuration, you can also place a `config.toml` inside a `.codex/` folder at the root of your vault (the project must be trusted first).

The global config file is local to your machine and is not committed to version control — which is intentional, since it may contain API keys or personal paths.

If the file does not exist yet, you can create it. If it does exist, open it now in any text editor before reading on.

## The TOML Structure

A minimal `config.toml` with one MCP server looks like this:

```toml
[mcp_servers.web-search]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-brave-search"]

[mcp_servers.web-search.env]
BRAVE_API_KEY = "your-api-key-here"
```

Breaking this down:

| Key | What It Means |
|---|---|
| `[mcp_servers.web-search]` | Defines an MCP server named "web-search" |
| `command` | The executable that starts the server (`npx`, `node`, `python`, etc.) |
| `args` | An array of arguments passed to the command |
| `[mcp_servers.web-search.env]` | Environment variables the server needs (e.g., API keys) |

## Examples Relevant to Humanities

### Web Search

Web search lets your AI find sources, check facts, and retrieve URLs from the live web — invaluable when you are tracing a citation or looking for recent scholarship.

```toml
[mcp_servers.web-search]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-brave-search"]

[mcp_servers.web-search.env]
BRAVE_API_KEY = "your-api-key-here"
```

You will need a free Brave Search API key from [brave.com/search/api](https://brave.com/search/api/).

### Zotero

The Zotero MCP server connects your AI to your personal Zotero library so it can search citations, retrieve metadata, and suggest references while you write.

```toml
[mcp_servers.zotero]
command = "npx"
args = ["-y", "zotero-mcp"]

[mcp_servers.zotero.env]
ZOTERO_API_KEY = "your-zotero-api-key"
ZOTERO_USER_ID = "your-numeric-user-id"
```

Your Zotero API key and user ID are available at [zotero.org/settings/keys](https://www.zotero.org/settings/keys).

## Adding Multiple Servers

You can list as many servers as you like in the same `config.toml`. Each `[mcp_servers.<name>]` section defines one server:

```toml
[mcp_servers.web-search]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-brave-search"]

[mcp_servers.zotero]
command = "npx"
args = ["-y", "zotero-mcp"]
```

Each server runs as a separate process and the AI can call any of them as needed within a single conversation. You can use the `/mcp` command in Codex CLI to see which servers are connected.

## Exercise: Add a Web Search MCP Server

1. Open (or create) `~/.codex/config.toml` in your home directory.
2. Add the `web-search` block shown above, inserting your Brave API key.
3. Save the file.
4. Restart Codex CLI and start a new conversation.
5. Ask: `"Search the web for recent scholarship on [your research topic]."`

If the server is configured correctly, Codex CLI will invoke the web search tool and return live results with source URLs.

> [!caution] Only Install MCP Servers You Trust
> An MCP server runs as a process on your computer with the permissions of your user account. A malicious server could read files, make network requests, or execute code. Before adding any MCP server:
> - Check that it is published by a reputable source (the official MCP organization, a well-known open-source project, or a trusted colleague).
> - Review the server's source code if you are technically able to do so.
> - Never paste an MCP configuration you found in an unknown forum post without verifying what it does.

> [!summary] Key Takeaway
> MCP servers are configured in `~/.codex/config.toml` using TOML format. Each `[mcp_servers.<name>]` section specifies the command to run, any arguments, and any environment variables (such as API keys). Add only servers from sources you trust.
