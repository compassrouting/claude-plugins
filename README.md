# Compass for Claude

**Search the web, extract page data and run code in a sandbox from one Claude chat.** Compass checks which tools can do the job. You can switch providers for one workflow and leave the others alone.

[Open Plugins in Claude](https://claude.ai/customize/plugins) · [Claude Code](#claude-code) · [Try a preview](#try-a-preview) · [Skills and data use](plugins/compass/README.md)

## Add Compass in Claude

1. Open **Plugins → Discover** and search for **Compass**.
2. If it’s missing, choose **Add → Add marketplace → Add from a repository**. Paste `compassrouting/claude-plugins`, then search again.
3. Select **Compass → Add**. Under **Connectors**, sign in and approve one Compass workspace, or reuse its existing connection.

You can start in Claude. You’ll need [workspace access](https://www.compassrouting.com/#join) to use the tools. Your organization may restrict plugins or connectors.

## Try a preview

Paste this into a new chat to check your workspace and see a route without starting a paid job.

> Which Compass workspace am I using? For my price tracker, preview which tools can return every link on https://example.com/. Don’t fetch the page or change any settings.

| Next, ask Claude to… | Example |
| --- | --- |
| Find sources | Find the latest release notes for Node.js 22. |
| Extract links | Read the release page and list its security fixes with source links. |
| Run code | Test my parser in a temporary Node.js 22 sandbox. |

Enabled workspaces can also delegate a coding task, such as writing regression tests for the parser. Live runs may incur charges and send approved inputs to providers.

## Claude Code

Check `/plugin` first. If Compass is already installed, use that copy. Otherwise, in Claude Code 2.1.275 or later, run this in your session.

```text
/plugin install compass --marketplace compassrouting/claude-plugins
```

<details>
<summary>Install the marketplace and plugin separately</summary>

```text
/plugin marketplace add compassrouting/claude-plugins
/plugin install compass@compass-plugins
```

</details>

Run `/reload-plugins`, then open `/mcp` and select Compass to sign in. If account sign-in is unavailable, see [connection options](https://api.compassrouting.com/compass).

[Connection help](https://api.compassrouting.com/compass#help) · [Privacy](https://www.compassrouting.com/privacy) · [License](plugins/compass/LICENSE)
