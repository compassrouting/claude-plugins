# Compass Routing for Claude

Find sources, extract links from a page or run code in a sandbox. Compass checks which tools can deliver the result you need. You can switch providers for one workflow without rewriting your app or changing other workflows.

## Connect your account

1. Add **Compass Routing** in Claude. Open **Compass Routing → Connectors**.
2. Reuse the connection to your workspace or select **Connect** and sign in to Compass. Review the workspace and permissions before approving.
3. In a new chat, ask **Which Compass workspace am I connected to?**

You need [workspace access](https://www.compassrouting.com/#join). Only approve the Compass server at `https://api.compassrouting.com/mcp`. Keep credentials out of chat.

### Already using Compass?

Keep only one copy. If you already use Compass from the custom marketplace or an uploaded ZIP, you can keep that installation. The shortcuts below are for the **Compass Routing** directory plugin.

In Claude Code, check `/plugin` for the synced plugin and `/mcp` for the Compass connection.

## Try a preview

> For my pricing-monitor workflow, preview whether Compass can return all the links from https://example.com/. Do not fetch the page, spend credit or change settings.

## Choose a skill

Open **+** or type `/` to find Compass skills. In Claude Code, use these commands directly.

| Skill | Example |
| --- | --- |
| `/compass-routing:research` | Find the past week’s W3C posts on accessibility. |
| `/compass-routing:extract` | Read https://example.com/ and return its links. |
| `/compass-routing:sandbox` | Preview a Node 22 sandbox with port 3000. Do not start it. |
| `/compass-routing:compass` | Which capabilities are available for my pricing-monitor workflow? |

For delegated coding work, ask `/compass-routing:compass` to check for `harness_capabilities` and preview a test-writing workflow. Workspace permissions determine whether Claude can delegate. A preview starts no worker. Requested runs can incur charges.

## What you share

Claude sends tool inputs to Compass, including for previews. Compass returns workspace information, routing decisions and requested results to Claude. Live requests send search terms, URLs, commands or files to the selected providers. Compass logs URLs, search terms, provider, duration and cost.

Delegated instructions and files go to your workspace’s execution service, which may use a model provider and retain files and results. Share only authorized inputs. To disconnect, revoke access under **Connections** in Compass.

[Setup guide](https://api.compassrouting.com/compass) · [Connection help](https://api.compassrouting.com/compass#help) · [Privacy](https://www.compassrouting.com/privacy)
