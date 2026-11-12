# Slack MCP — AI Agent Tools for Slack

Slack MCP server with 66 tools for AI agents: send and read messages, search history, manage channels, users, files, and team analytics. Connect Claude, Cursor, or any MCP client.

**Run it on the Apify Store:** https://apify.com/red.cars/slack-mcp

> [ScraperFleet data page](https://scraperfleet.com/actors/slack-mcp/)

## What it does

One MCP server that gives your AI agent a full Slack toolkit:

- Messaging: post, read, and reply in channels and DMs.
- Search: query message history to find answers fast.
- Channels: create, list, join, and manage channel settings.
- Users: look up members and presence.
- Files: upload and fetch files.
- Analytics: summarize activity without leaving the agent.

## Quick start

1. Open the actor page: https://apify.com/red.cars/slack-mcp
2. Add your Slack bot token to the input.
3. Point your MCP client (Claude, Cursor, or any MCP client) at the server.

## Pricing

Pay per event on Apify's managed platform. You pay for the tool calls your agent actually makes, with a $0.00005 actor-start event. No subscription.

## How it compares

| Actor | Users | Model |
|---|---|---|
| **slack-mcp (this one)** | 1 | 66 Slack tools, pay per event, runs on Apify |
| constant_quadruped/slack-mcp-server | 3 | Generic Slack MCP wrapper |
| inovaflow/mcpify-slack | 1 | Slack bot that proxies other MCP tools |
| bhansalisoft/slack-mcp-server | 1 | Generic Slack MCP wrapper |
| parseforge/slack-mcp | 1 | Generic Slack MCP wrapper |

If you're comparing slack mcp tools on the Apify Store, the difference is scope: this server carries 66 Slack tools in one place with documented inputs and outputs, priced per event instead of per month.

## FAQ

**Which MCP clients work?**
Any client that speaks MCP: Claude, Cursor, and other agent frameworks.

**What do I need to connect?**
A Slack bot token with the scopes for the tools you want to use.

**How is it priced?**
Pay per event. Each tool call books its own charge, so light agents pay little and heavy agents pay per use.

**Where do results land?**
In the actor's dataset on Apify, ready via API, webhook, or download.

## Links

- Apify Store: https://apify.com/red.cars/slack-mcp
- ScraperFleet data page: https://scraperfleet.com/actors/slack-mcp/
