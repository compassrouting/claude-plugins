---
name: migrate
description: Move one existing scrape, search or sandbox call to Compass without changing what its callers receive. Use to map a provider SDK or HTTP call, prove parity on fixtures and keep a rollback.
---

# Migrate one call to Compass

Move one call at a time. The code that consumes its result should not notice the change.

Choose one trusted Compass connection. If several could apply, ask which to use before reading workspace data. Call `status({"summary":true})` and stop if the workspace or project is unclear or unexpected. Follow that connection’s live tool list and schemas. Keep credentials and private data out of chat and tool inputs.

## Record current behavior

With permission, read the call, its wrapper, every consumer and the tests. Stay inside the current project and skip secret files. Write down what must stay the same.

- Inputs, including defaults and provider-specific options.
- Output fields that consumers use, with their types, order and missing values.
- Timeouts, retries, concurrency, paging, redirects, empty results and error types.
- Whether the provider was chosen on purpose or is incidental.

Draft sanitized fixtures of the inputs and parsed results. Show the proposed files and get approval before saving fixtures locally. For a preview, keep them in chat.

Where local `setup` is listed, it can scan one file as a starting point without uploading it.

```text
setup({"path":"src/prices.ts","symbol":"readPrice"})
```

The scan reads text and can miss wrappers, so still trace the callers. It also proposes a `function` name taken from the code. Choose a stable name for the workflow instead, such as `pricing-monitor`, and use that same name in `route` and the app. Use `confirm` only after approval to save project needs. Editing the app requires separate approval.

## Check for a compatible route

Map every feature the code uses to a capability ID. Check them in one `require` list.

```text
capabilities({"require":["scrape.include_links"]})
route({"job":"scrape","function":"pricing-monitor","require":["scrape.include_links"]})
```

- If a needed feature has no live field, such as a signed-in page or a browser action, keep the existing call and say what is missing. Never drop the feature.
- If the provider was chosen on purpose, pass its `provider` ID on the preview and in the new request. This also removes one variable while you test. A pin disables fallback, so removing it later is a separate, approved step.
- If the current provider is unavailable through Compass, say so. Moving to another provider changes more than the client, and the user should decide.

## Map the contract

| Current behavior | With Compass |
| --- | --- |
| Page text and the address after redirects | `markdown` and `final_url` |
| Links, HTML, images or selected fields | Request each one explicitly |
| Search filters | Send each filter, with `strict_params` if all are mandatory |
| Number of results | Send the old number as `max_results`. HTTP requests default to 10 |
| Missing title, snippet or date | Null. Only a result’s `url` is always present |
| No search results | A successful empty list, not an error |
| A command that fails or runs out of time | A successful response with a nonzero `exitCode`, and `timedOut` at the limit |
| Provider error types | Map the Compass error `code` to the errors callers already handle |

Keep the adapter at the existing boundary so callers stay unchanged. Replace the old retries and provider fallback with the two rules below. Make the outer timeout longer than the Compass deadline, two minutes by default for web requests. Keep the key on the server.

- **Retries.** Retry a 429 or 503 automatically only if Compass confirms nothing started and nothing was charged. If `Retry-After` is present, wait at least that many seconds. Limit attempts and return the refusal if the delay exceeds the caller’s deadline. Compass handles provider fallback.
- **Lost replies.** A 429 `providers_rate_limited` can include a sandbox charge even if the command never ran. Treat any refusal with uncertain cost or effects like a lost reply. A timeout, a dropped connection, a 500, a 502, a 504 or a 503 without `Retry-After` can leave the outcome unknown. Check **Requests** on the tool’s dashboard page and any side effects before considering a retry. A request missing from that list may still have run. Never automatically repeat paid or state-changing work. Set `idempotent` on a sandbox request only if running its command twice is harmless. It does not prevent a second charge.

## Prove parity

Show the diff and get approval before editing. Run the same fixtures through the old and new adapters. Compare the parsed values that consumers receive, not the raw provider responses. Include an empty result, a missing field, a refused request and a timeout.

Make live requests only if the user asks. Pages and search results change, so run the old and new calls close together and explain each difference. A difference is not automatically a regression, but the user decides whether to accept it.

## Switch over and roll back

Use the project’s existing feature switch if it has one. Otherwise, make a single change that can be reverted by itself. Keep the old client and its credentials until the user approves removing them. To roll back, restore the previous adapter. That does not undo requests already sent.

Check the first real requests by ID in `activity` or under **Requests** on the tool’s dashboard page. A signed-in chat sees only its own requests. Report the call moved, fixtures checked, live requests, accepted differences, known cost and the exact rollback step. Changing the saved route is a separate decision.
