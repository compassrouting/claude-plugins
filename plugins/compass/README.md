![Compass](assets/compass.svg)

# Compass for Claude

Find sources, read a page or run code in a temporary sandbox. Enabled workspaces can also delegate coding tasks. Tell Claude what you need, such as a list of links or a specific Node version. Compass checks every requirement together so you can switch providers for one workflow without changing the others.

## Connect your account

1. Open [Plugins in Claude](https://claude.ai/customize/plugins). Choose **Add → Add marketplace → Add from a repository** and enter `compassrouting/claude-plugins`.
2. In **Discover**, select **Compass** and click **Add**. If you prefer a ZIP, skip the marketplace and choose **Add → Upload plugin** with [claude-plugin.zip](https://api.compassrouting.com/compass/claude-plugin.zip) still zipped.
3. Open **Compass → Connectors**. Reuse an existing connection to the right workspace or choose **Connect** and approve access to one workspace. If browser sign-in is unavailable, see [connection options](https://api.compassrouting.com/compass).
4. In a new chat, enable just that Compass connection and ask **Which Compass workspace am I connected to?** Check the answer before sharing any project data.

You need [Compass workspace access](https://www.compassrouting.com/#join). Managed Claude accounts may restrict [plugin sources](https://support.claude.com/en/articles/13837440-use-plugins-in-claude). Only approve the Compass server at `https://api.compassrouting.com/mcp`. Keep credentials out of chat.

### Using Claude Code?

Check `/plugin` first. If Compass has synced from Claude, use that copy. If the [setup guide](https://api.compassrouting.com/compass) offers account sign-in for Claude Code, run this command in Claude Code 2.1.275 or later.

    /plugin install compass --marketplace https://api.compassrouting.com/compass/marketplace.json

Run `/reload-plugins`, then select Compass in `/mcp` to sign in.

## Try a preview

> For my pricing-monitor workflow, preview whether Compass can return all the links from https://example.com/. Do not fetch the page, spend credit or change settings.

## Choose a skill

Open **+** or type `/` to find Compass skills. In Claude Code, use these commands directly.

| Skill | Example |
| --- | --- |
| `/compass:research` | Find the past week’s W3C posts on accessibility. |
| `/compass:extract` | Read https://example.com/ and return its links. |
| `/compass:sandbox` | Preview a Node 22 sandbox with port 3000. Do not start it. |
| `/compass:compass` | Which capabilities are available for my pricing-monitor workflow? |

For delegated coding work, ask `/compass:compass` to check for `harness_capabilities` and preview a test-writing workflow. Workspace permissions determine whether Claude can delegate. A preview starts no worker. Requested runs can incur charges.

## What you share

Claude sends tool inputs to Compass, including for previews. Compass returns workspace information, routing decisions and requested results to Claude. Live requests send search terms, URLs, commands or files to the selected providers. Compass logs URLs, search terms, provider, duration and cost.

Delegated instructions and files go to your workspace’s execution service, which may use a model provider and retain files and results. Share only authorized inputs. To disconnect, revoke access under **Connections** in Compass.

[Setup guide](https://api.compassrouting.com/compass) · [Connection help](https://api.compassrouting.com/compass#help) · [Privacy](https://www.compassrouting.com/privacy)
