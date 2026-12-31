# Compass Routing for Claude

Find sources, extract page data and run code in sandboxes. Compass checks which providers support every feature you need, so you can change one workflow without rewriting your app. Where enabled, you can delegate coding tasks such as writing tests.

A preview starts no coding task. When you delegate to Compass’s hosted coding agent, Anthropic runs the Claude AI model that writes the answer and proposes file changes.

## Connect your account

Browser sign-in requires a Compass team workspace. For a personal workspace, follow [personal setup in Connect](https://app.compassrouting.com/connect) with a supported client if your workspace permits key access. Keep one Compass connection.

1. Add **Compass Routing** in Claude. Open **Compass Routing → Connectors**.
2. Reuse the connection to your workspace. If you need a new connection, select **Connect** and sign in when offered. Review the workspace and permissions before approving.
3. In a new chat, ask **Which Compass workspace am I connected to?**

Only approve the Compass server at `https://api.compassrouting.com/mcp`. Keep credentials out of chat.

### Already using Compass?

Keep one copy. If you already use the custom marketplace or an uploaded ZIP, your current copy still works. The shortcuts below are for **Compass Routing** in the directory.

In Claude Code, check `/plugin` for the synced plugin and `/mcp` for the Compass connection.

## Try a preview

> For my pricing-monitor workflow, preview whether Compass can return all the links from https://example.com/. Do not fetch the page or change settings.

## Choose a skill

Open **+** or type `/` to find Compass skills. In Claude Code, use these commands directly.

| Skill | Try asking |
| --- | --- |
| `/compass-routing:compass` | Which workspace am I connected to and what can I use? |
| `/compass-routing:research` | Find W3C posts on accessibility from the past week. |
| `/compass-routing:extract` | Read the product page I shared and list its checkout links. |
| `/compass-routing:sandbox` | Preview a Node 22 sandbox with port 3000. Do not start it. |
| `/compass-routing:plan` | Can one workflow find recent pages and another extract links? Preview both. |
| `/compass-routing:integrate` | Show how to add a price tracker to my new app. |
| `/compass-routing:migrate` | Check if my scraper can move to Compass without changing the parser. |
| `/compass-routing:compare` | Preview a trial of two providers on the same page. Do not run it. |
| `/compass-routing:switch` | Show how to lower the cost of pricing-monitor without changing other routes. |
| `/compass-routing:diagnose` | Why did the last request fall back, and what did each attempt cost? |
| `/compass-routing:delegate` | Preview which coding agent could write tests for my parser. |
| `/compass-routing:review` | Map my project’s web data calls locally. Show me the summary before sharing. |

A route preview checks compatibility without running the job. Available actions depend on workspace permissions.

## Preview a coding task

> Preview which harness and model could write tests on Node 22. Show a sample if that’s all I can preview. Don’t start a task.

Check the workspace with `status`. When `harness_capabilities` is listed, use it to find a matching workflow and preview with `harness_plan`. Stop at the preview when `execution: false`.

If only `preview_delegation` is available for coding tasks, browse the sample catalog with `preview_delegation({})`. Try `preview_delegation({"function":"generate-tests","require":["edit","node22"]})` for an illustrative route marked `sample: true` and `execution: false`. Send no task text, files or keys.

For a requested run without execution access, stop and open [Agent harnesses](https://app.compassrouting.com/harnesses). Never substitute a sandbox or a sample. A preview starts no worker. Requested runs can incur charges.

## What you share and control

- **Previews and runs.** Claude sends tool inputs to Compass, including for previews. Live requests can send search terms, URLs, commands or files to selected providers. Claude receives workspace details, routing decisions and requested results. Compass logs URLs, search terms, provider, duration and cost.
- **Your project.** With permission, Claude inspects relevant files locally. A review sends no source code to Compass. Where supported, saving a redacted summary replaces this agent’s previous dashboard review after your approval. For integration or migration, review and approve the proposed edits before Claude changes local files.
- **Shared settings.** When you describe a web workflow or add one to shared routing, Compass may send the job type and purpose to an Anthropic model for classification, even during a dry run. Use a generic description without private details. Approve the exact change before Claude saves a workflow or changes shared routing. A connection alone gives no such approval.
- **Sandboxes.** Requested runs can execute commands, write files and start or stop processes. Live calls and open sandboxes can incur charges.
- **Hosted coding tasks.** Anthropic receives your instructions, supplied files and relevant session history when you run or continue a task with Compass’s hosted coding agent. Review the generated changes before using them.
- **Other coding agents.** If your workspace uses its own execution service, it chooses the model provider. For example, OpenAI runs GPT on a direct OpenAI connection. Check which service will receive your files before you delegate.
- **Task records.** Your execution service and its model provider may retain files and results. Compass stores task and session identifiers, routing details and request hashes for follow-ups and retries.

To disconnect, revoke access under **Connections** in Compass.

[Setup guide](https://api.compassrouting.com/compass) · [Connection help](https://api.compassrouting.com/compass#help) · [Privacy](https://www.compassrouting.com/privacy)

For help, contact founders@compassrouting.com with the request ID. Omit credentials, files and private results.
