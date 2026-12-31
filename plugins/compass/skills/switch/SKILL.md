---
name: switch
description: Change how one Compass workflow is routed, with a preview, approval and rollback. Use to favor cost, accuracy or speed for one part of an app, or hand a provider pick back to Compass, while other workflows stay the same.
---

# Switch one workflow’s route

Change only the workflow the user named. Its callers and every other workflow should keep working as they do now.

Choose one trusted Compass connection. If several could apply, ask which to use before reading workspace data. Call `status({"summary":true})` and stop if the workspace or project is unclear or unexpected. Follow that connection’s live tool list and schemas. Keep credentials out of chat and tool inputs.

## Choose the smallest change

| The user wants | Do this |
| --- | --- |
| Another provider for one call | Pass `provider` on that call. Nothing is saved and fallback is off |
| Evidence before deciding | Preview `compare` on one task |
| Lower cost, better accuracy or more speed for one workflow | Preview `change` with `priority` and the workflow as `part` |
| Compass to choose again | Preview `change` with `first` set to null for that `part` |
| A named provider first from now on | Ask a workspace administrator to choose it for that workflow under **App parts** on the tool’s dashboard page. `change` refuses it |
| A tool or workflow removed | Ask a workspace administrator to remove it in the dashboard. `change` refuses it |

A `priority` change without `part` applies to the whole workspace. Never widen the scope to get a different provider.

## Check access and record the baseline

Seeing `change` in the tool list is not consent to use it. Hosted Compass may ask the user for separate routing approval, even for a dry run. Say what the approval allows and let the user decide in the client. It grants access to the tool. It does not approve a particular change.

If the user declines, or `change` is missing or refused, show the proposed change, name the dashboard page and stop. Never switch credentials, accounts or servers to get around the limit. A local project has one priority for all its workflows, so it cannot save a change for just one.

Ask for the named workflow with `status({"function":"pricing-monitor"})`, substituting its actual name. A general status can omit details in larger workspaces. Record its `priority`, `priority_from` and `order` for rollback. If any are missing, stop before changing settings. Preview this workflow with its real requirements and one other workflow that should stay unchanged.

```text
capabilities({"require":["scrape.include_links"]})
route({"job":"scrape","function":"pricing-monitor","require":["scrape.include_links"]})
```

## Preview the change

```text
change({"version":1,"dry_run":true,"changes":[{"change":"priority","part":"pricing-monitor","to":"cost"}]})
```

Show the user the new setting, who would go first, what stays the same and the rollback. A dry run saves nothing.

- The same provider can stay first. A priority changes how Compass ranks providers and guarantees no particular winner. If it would not achieve the goal, say so and stop.
- An answer without a `confirm` value means there is nothing to change.
- A refusal changes nothing. Explain the reason. Never try a broader change instead.
- Check that the new first provider still meets the workflow’s requirements. Required features come before priority.

## Save after approval

Once the user approves this exact change, send the same `changes` with the returned `confirm` and without `dry_run`. Compass saves all the changes or none.

The new route applies from the next request without a code change. Calls that name a `provider` ignore it. For `confirm_stale`, the workspace or the reading changed after the preview. Preview again and ask again if the outcome differs. After a timeout, check the named workflow’s status first because the change may already be saved.

## Verify and roll back

Preview both workflows again with the same requirements. Report the setting and first provider before and after, and confirm that the other workflow did not move. The dashboard’s **Switch log** keeps a record of the change. A preview proves the saved order, not the next live result. Use `activity` or **Requests** on the tool’s dashboard page after the app’s next normal request. Don’t send a paid request just to test the switch unless the user asks.

To roll back, preview the reverse change with the recorded priority. Use null if the workflow followed the workspace’s priority before. Get approval and save it with its own `confirm`. A rollback affects future requests only. If the first provider had been chosen in the dashboard, only a workspace administrator can restore that choice there.
