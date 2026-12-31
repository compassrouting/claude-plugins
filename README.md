![Compass for Claude: a request leaves your app, crosses a contour map and reaches one developer tool, then the next takes another way](assets/compass-banner.gif)

[**Open Plugins in Claude ↗**](https://claude.ai/customize/plugins) · [Claude Code](#claude-code) · [Try a preview](#try-a-preview) · [Skills and data use](plugins/compass/README.md)

Search the web, extract links and test code in one Claude chat. Compass finds tools that meet each workflow’s requirements, so you can switch providers for one step without changing the rest.

A preview starts no coding task. When you delegate to Compass’s hosted coding agent, Anthropic runs the Claude AI model that writes the answer and proposes file changes.

## Add Compass in Claude

Browser sign-in requires a Compass team workspace. For a personal workspace, follow [personal setup in Connect](https://app.compassrouting.com/connect) with a supported client if your workspace permits key access. Keep one Compass connection.

1. Open **Plugins**. If **Compass** or **Compass Routing** is already installed as a plugin, go to step 3.
2. Choose **Add → Add marketplace → Add from a repository**. Paste `compassrouting/claude-plugins` and select **Sync** if prompted. In that marketplace, choose **Compass → Add**.
3. Under **Connectors**, reuse your existing connection to `https://api.compassrouting.com/mcp` or sign in and approve one Compass workspace.

Your organization may restrict plugins or connectors.

## Try a preview

Paste this into a new chat to check your workspace and preview a route. Compass won’t fetch the page.

> Which Compass workspace am I using? For my price tracker, preview which tools can return every link on https://example.com/. Don’t fetch the page or change any settings.

Enabled workspaces can also delegate a coding task, such as writing regression tests for a price parser. Live runs may incur charges and send approved inputs to providers.

**Building an app?** Try `/compass:plan` to separate finding pages from reading them. Use `/compass:compare` to preview alternatives and `/compass:switch` to propose a change for just one workflow. [See all Compass skills](plugins/compass/README.md#choose-a-skill).

Already using **Compass Routing** from the directory? Use the [`/compass-routing:` shortcuts](directory/compass-routing/README.md#choose-a-skill) in your existing installation.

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

[Connection help](https://api.compassrouting.com/compass#help) · [Contact Compass](mailto:founders@compassrouting.com) · [Privacy](https://www.compassrouting.com/privacy) · [License](plugins/compass/LICENSE)
