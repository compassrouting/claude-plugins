# Sandbox tasks and delegated work

Browser sign-in excludes the separate sandbox task runner (`task_*`). Never request credentials or change connections to enable it.

For a command the user supplies, check whether `sandbox` is available. For delegated coding work, follow the [delegation guide](../SKILL.md#delegate-a-coding-task).

Check the workspace with `status`. When `harness_capabilities` is listed, use it to find a matching workflow and preview with `harness_plan`. Stop at the preview when `execution: false`.

If only `preview_delegation` is available for coding tasks, browse the sample catalog with `preview_delegation({})`. Try `preview_delegation({"function":"generate-tests","require":["edit","node22"]})` for an illustrative route marked `sample: true` and `execution: false`. Send no task text, files or keys.

For a requested run without execution access, stop and open **Agent harnesses** in the Compass dashboard. Never substitute a sandbox or a sample. A preview starts no worker. Requested runs can incur charges.
