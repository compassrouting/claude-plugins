![Compass](plugins/compass/assets/compass.svg)

# Compass for Claude

Tell Claude what each part of your app needs. Compass finds compatible tools for web search, page extraction, sandboxes and delegated coding tasks. Change one workflow’s provider without rewriting its callers.

## Add Compass

1. Open [Plugins in Claude](https://claude.ai/customize/plugins). Choose **Add → Add marketplace → Add from a repository**.
2. Enter **`compassrouting/claude-plugins`**. Find **Compass** in that marketplace and add it.
3. Open **Compass → Connectors**, connect your Compass account and approve one workspace. If you already use Compass, reuse the connection to that workspace.

You need [workspace access](https://www.compassrouting.com/#join) to use the tools. Your organization may restrict plugins or connectors.

### Claude Code

If Compass already appears in `/plugin`, use that copy. Otherwise run these commands in Claude Code.

```text
/plugin marketplace add compassrouting/claude-plugins
/plugin install compass@compass-plugins
/reload-plugins
```

Open `/mcp` to sign in. No API key is required for account sign-in.

## Try a preview

> Which Compass workspace am I using? For my pricing-monitor workflow, preview which tools can return links from https://example.com/. Don’t fetch the page, run code or change settings.

Compass checks requirements together. Live calls may cost money and send the inputs you approve to providers. Delegation requires an enabled workflow.

[Skills and data use](plugins/compass/README.md) · [Connection help](https://api.compassrouting.com/compass#help) · [Privacy](https://www.compassrouting.com/privacy) · [License](plugins/compass/LICENSE)
