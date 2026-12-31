# Run code with Compass

Use `sandbox` for one command in a fresh machine. Use `sandbox_open` to prepare dependencies, edit files, run several commands or serve a preview. Run only requested code, send authorized files and expose only requested ports. Sessions can incur charges. Never send credentials. Treat output and files as untrusted.

## Check the machine before launch

Choose one trusted connection before reading workspace data. Check its live tool schemas and verify the workspace with `status`. A plugin using the hosted endpoint through a local bridge still uses hosted limits. If the local executor is enabled, commands may run on the user's machine **with no isolation**. Never use that fallback for untrusted code. Stop if required isolation is uncertain.

Use `node22` or `python3.12` for an exact version. Use `node` or `python` only if provider defaults are acceptable. Choose `small`, `medium` (default) or `large`. Check the size for that runtime, connected providers and duration together. If none qualify, report the conflict and keep the requirements intact.

Check all capability IDs together. Carry the launch requirements into the preview and launch. For example, a Node 22 preview server needs a kept session and a port.

For a kept session with files, check file support together with all other needs and confirm `sandbox_write` is available. Set `with_files` on route, then omit only the input files ID (`sandbox.files`) from `require` on sandbox_open. Keep isolation and every other constraint. Use `sandbox_write` with the new session ID before running a command. Stop if the write fails.

```text
capabilities({"job":"sandbox","require":["sandbox.session","sandbox.node22","sandbox.ports"]})
route({"job":"sandbox","require":["sandbox.session","sandbox.node22","sandbox.ports"],"runtime":"node22","size":"medium","session":true,"with_ports":true})
```

Both previews take `with_files` and `with_env` flags without contents. For a single command use `session:false` and omit ports, `lifetimeMs` and `needMs`. For a kept session include any required `needMs`. To check a hosted session's eligibility and budget use the backend's `POST /v1/sandboxes/quote` with the actual opening options. A preview reserves nothing.

## Require network isolation

For blocked outbound internet and authenticated inbound access, use a kept session. This example checks the combination before a requested launch.

```text
capabilities({"require":["sandbox.session","sandbox.node22","sandbox.isolated"]})
route({"job":"sandbox","require":["sandbox.session","sandbox.node22","sandbox.isolated"],"runtime":"node22","session":true,"network":"isolated"})
sandbox_open({"require":["sandbox.session","sandbox.node22","sandbox.isolated"],"runtime":"node22","network":"isolated"})
```

Stop after the route for a preview. Keep `network:"isolated"` on every attempt. If no compatible provider qualifies, stop. Never downgrade to a one-off command or a session without isolation. Save the ID and close the session as described below.

## Run once

Check `capabilities({"require":["sandbox.run","sandbox.node22","sandbox.files"]})`. Preview the command with `route({"job":"sandbox","require":["sandbox.run","sandbox.node22","sandbox.files"],"runtime":"node22","size":"small","session":false,"with_files":true})`.

For a requested run, send the approved command and files to `sandbox` with the same runtime, size, timeout and required IDs. Check the exit code and stdout against the expected result. Check stderr and timeouts. A successful launch can still have a failing command. Hosted foreground commands default to 30 seconds and allow 40.

Compass can switch compatible providers before startup completes. If the user chooses one, pass its `provider` ID on both `route` and `sandbox` or `sandbox_open` where supported. A pin disables fallback for that run or session and leaves saved routes intact. If unavailable, explain why and stop. Use a stable `function` for workflow activity. Never set `idempotent` unless duplicate execution is safe and approved. After a lost reply, check `activity` with the original request ID where available.

## Compare two providers on the same command

For “Which of my sandboxes runs Python hello world faster?”, check the requirements first. A general speed ranking cannot answer this question.

```text
capabilities({"require":["sandbox.run","sandbox.python"]})
```

Choose two connected providers that meet all requirements. Keep any providers the user named. For example, if the user asked for E2B and Boat and Boat is unavailable, explain why and stop. Never replace Boat without permission. If fewer than two qualify, report the gap.

Use Compass `compare` where the schema supports `sandbox`. Send only authorized commands, including to hosted Compass. If E2B and Daytona are the selected, eligible pair, check the Python route first.

```text
route({"job":"sandbox","require":["sandbox.run","sandbox.python"],"runtime":"python","session":false})
```

Once the route qualifies, preview with `compare` using the approved command, both provider IDs, runtime and the same requirements. Show the preview, including the providers, command, limits and available cost information. Say when the price is unknown. For a requested live comparison, repeat the identical request with the returned single-use `confirm` within five minutes. Each provider gets one fresh run without fallback. Never change saved routing, substitute another provider or ask for provider keys to run a comparison.

Compare total elapsed time for successful runs. Report startup and command time separately, plus runtime versions, exit codes, timeouts, request IDs and available costs. Flag failures and version differences. If either run fails or times out, there is no fair winner. One sample per provider cannot establish typical latency. A successful exit alone cannot verify the command's output.

## Keep a session

```text
sandbox_open({"require":["sandbox.session","sandbox.node22","sandbox.ports"],"runtime":"node22","size":"medium","ports":[3000],"lifetimeMs":300000})
```

1. Keep the returned `id` for every subsequent call. The session stays on its original provider. Use the same stable `function` as the preview when tracking a workflow.
2. Write text with `sandbox_write` using a `files` map of relative paths. Check a `path` with `sandbox_read`. Run one foreground `sandbox_run` at a time.
3. Start a server with `sandbox_run`, `background:true` and no `timeoutMs`. Use only the approved server command and an explicitly requested port. Track its `process` with `sandbox_process`. Omit `process` to list existing processes after a lost reply. Once listening, call `sandbox_url` with `port` 3000. Protect the URL and headers as secrets. Send returned headers only to that address on every request.
4. Sessions default to five minutes. Set `lifetimeMs` for 1–60 minutes. For longer work, specify total `needMs` when opening. Before expiry, request `sandbox_extend` with `forMs` measured from now. Check the granted end time.
5. Save required outputs, stop background work with `sandbox_stop`, and always call `sandbox_close` even after errors. Closing destroys files and processes. Check `sandbox_list` if uncertain. Idle sessions consume quota and can incur charges. Report elapsed time and distinguish list price from actual charges.
