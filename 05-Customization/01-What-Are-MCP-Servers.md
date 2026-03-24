# What Are MCP Servers?

> [!tip] Layer 5 — Customization
> You have learned how to take notes, build structured data, and run analysis. Now you will learn how to extend your tools so they can do things they cannot do out of the box.

## The Core Idea

MCP stands for **Model Context Protocol**. It is an open standard that lets AI agents connect to external tools and data sources.

Think of it this way: by default, your AI assistant (OpenCode / Claude) knows a great deal about the world from its training, but it cannot reach outside itself. It cannot browse the web right now, look up a record in your Zotero library, or query a historical database. MCP servers close that gap.

> [!analogy] MCP servers are like plugins for your AI assistant — they give it new abilities.
> Just as Obsidian gains new features when you install a community plugin, your AI agent gains new capabilities when an MCP server is connected to it.

## What Does an MCP Server Actually Do?

An MCP server is a small program that runs on your computer (or remotely) and **exposes a set of tools** that the AI can call. When you ask the AI to do something, it can decide to invoke one of those tools, receive the result, and use it in its response.

The AI does not call tools blindly — it chooses them when they are relevant to what you have asked, exactly the way a skilled researcher chooses the right reference work for the task at hand.

## Examples Relevant to Humanities Scholars

| MCP Server | What It Gives Your AI |
|---|---|
| **Web search** | Live access to the open web — find sources, check facts, retrieve URLs |
| **Zotero** | Read and search your personal Zotero library of citations |
| **CBDB** | Query the China Biographical Database for prosopographical data |
| **Database / SQL** | Run queries against any structured dataset you maintain locally |
| **Filesystem** | Read and write files in specific folders on your computer |

These are not hypothetical. Scholars have already built MCP servers for Zotero and for structured historical databases. The ecosystem is growing rapidly.

## What MCP Servers Are Not

- They are not the same as Skills (see [[02-What-Are-Skills]]). Skills teach the AI *how* to do a task; MCP servers give the AI access to an external resource.
- They are not plugins for Obsidian itself. They extend the AI agent, not the note-taking interface.
- They do not run automatically. The AI invokes a tool only when it is appropriate to your request.

## What Comes Next

This tutorial is conceptual. The hands-on configuration steps — where to put the JSON, how to test that a server is working — are in [[04-Configuring-MCP-Servers]].

> [!summary] Key Takeaway
> MCP servers extend your AI agent by connecting it to external tools and data sources. For humanities work, the most valuable examples are web search, bibliography managers like Zotero, and discipline-specific databases like CBDB.
