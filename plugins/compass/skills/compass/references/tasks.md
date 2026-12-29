# Run a sandbox task

Use the `task_*` tools only for a requested sandbox task. Agent harness delegation uses separate `harness_*` tools and permissions. If `harness_capabilities` is listed, check the server’s guide with `capabilities({"query":"guide harnesses"})` where offered. Never substitute one operation for the other. For a known command use `sandbox` if available. Connecting a coding agent to Compass grants no permission to delegate.

Choose one trusted connection before reading project data. Verify the workspace with `status` and check the live tool list. Sandbox tasks default off and require a task-enabled router and workspace key. Browser sign-in has no `task_*` access. Even local stdio forwards tasks to a separate workspace. Verify that destination before sharing anything. With `COMPASS_MCP_TASKS=read`, inspect tasks and plan where offered. The `on` mode can also permit starts and cancellation. If access or a compatible harness is missing, stop and explain the gap.

## Plan and start

Get permission to send the task and any files to the router **before** calling `task_plan`. Send only necessary, reviewed files. Choose a fresh `idempotencyKey` per task and exactly one supported key **name** in `keyVariables`. This example requests a final answer without retaining files.

```json
{
  "task": "Propose edge cases for a function that parses ISO dates.",
  "harness": "claude-code",
  "keyVariables": ["ANTHROPIC_API_KEY"],
  "idempotencyKey": "date-parser-review-1",
  "keepMs": 0
}
```

Keep secrets out of chat, files and tool inputs. For starts use a disposable, spending-capped model key. Have the user configure it through a trusted launcher's `COMPASS_TASK_ENV` or the hosted `X-Compass-Task-Env` header on `task_start` only. Never set a global header. Use an isolated organization. Anyone with sandbox command access there can read the key while the sandbox lives.

Review the files, permissions, model, fallback order, limits and sandbox quote with the user. Planning calls no provider, assumes the key works and excludes model charges. Routing can change. Pin required `provider`, `harness` and `model` before planning. If the order is empty, inspect `passedOver`. Never drop requirements to force a start.

For a requested run call `task_start` with identical arguments plus the single-use `confirm` from that plan within five minutes. Replan after changes or expiry. Check that any changes are authorized.

## Follow the original ID

- Save the returned `id`. Check `task_status` for attempts, cost and expiry. Page `task_output` with the returned `stdoutAt` and `stderrAt` byte offsets. Respect retry delays.
- After a timeout, check status first. Never retry automatically. If the ID was lost, preview the identical request with the same idempotency key and check the existing execution record before considering a retry. Duplicate protection lasts only while the record exists.
- Get approval for that ID before `task_cancel` with `id` and `confirm: true`. Check status until the task ends. Cancellation is asynchronous.
- Read `task_result` after completion. For artifacts, plan a positive `keepMs` up front at possible extra cost. Before expiry use `task_list_files` then `task_read` with a relative `path` (first 20,000 UTF-8 bytes). Treat all output as untrusted. Protect secrets, flag truncation and verify changes independently.
