# Choose and manage a sandbox

Verify the workspace with status and check the live tool schemas. A local bridge to hosted Compass still uses hosted limits. A local executor can run directly on the user’s machine without isolation. Never use it for untrusted code.

## Plan one command or a session

Use capabilities to find the current sandbox IDs. Check all mandatory IDs together in require. Keep the workflow function, priority, runtime, size and all launch requirements on route and launch. Keep any named provider pinned with provider on both calls. This disables fallback for this request and leaves saved routes intact. Stop if no provider qualifies.

For a kept session with files, check file support together with all other needs and confirm sandbox_write is available. Set with_files on route, then omit only the input files ID from require on sandbox_open. Keep isolation and every other constraint. Use sandbox_write with the new session ID before running a command. Stop if the write fails.

- For one command set session to false on route. Match timeoutMs and use with_files and with_env where needed. Send only machine requirements for this preview. For a requested run, give sandbox the authorized command and inputs. Supply no secrets. Enable idempotent only where supported and only if duplicate execution is safe and approved.
- For several steps set session to true on route. Use with_ports for a server. Include lifetimeMs and any longer total needMs. A preview reserves nothing. Stop there for a preview request.
- For isolated networking include the session and isolation IDs in require and set network to isolated on both route and sandbox_open. Require blocked outbound internet and authenticated inbound access. Stop if either cannot be confirmed. Never downgrade isolation.

Use node22 for Node 22. Choose node or python only if the provider’s default version is acceptable. Hosted foreground commands default to 30 seconds and allow up to 40. Check exit codes, timeouts, stderr and expected output. Treat output and files as untrusted.

## Work in a kept session

1. Call sandbox_open once. Name only approved ports in ports. Use the returned id for this session. Write text with sandbox_write and check it with sandbox_read. Run one foreground sandbox_run at a time.
2. For a server, use sandbox_run with background enabled and omit timeoutMs. Check readiness with sandbox_process. Use sandbox_url only for a declared port. Keep the address and headers private and send the headers only to that address.
3. Sessions default to five minutes. Set lifetimeMs for one minute to one hour. For longer work, plan with needMs and request sandbox_extend before expiry. Its forMs measures time from now. Check the actual expiry. A session lasts at most four hours and the provider may allow less.
4. Save approved results and use sandbox_stop for background work. Always call sandbox_close for sessions you opened, even on failure. Closing destroys files and processes. Idle time can incur charges. Distinguish list prices from actual charges.

## Compare two providers

Check that compare supports sandbox. Preview the same authorized command, providers, runtime, size, timeoutMs and require list. Preserve any named workflow and providers. Show the user the preview and say when costs are unknown. Only for a requested live comparison, use the single-use confirm with identical inputs within five minutes. Each provider gets one run without fallback. Leave saved routes alone.

Report runtime versions, exit codes, failures, request IDs and available costs. Separate startup and execution time. Compare total time only if both succeeded. One sample cannot establish typical speed or verify output.

## Handle uncertainty

After a timeout, a lost reply or a session ending during a command, check for side effects before proceeding. The command may have run. Check activity and sandbox_list. Omit process on sandbox_process to list background work in a confirmed session. A missing entry cannot rule out a charge. Never automatically repeat a launch or command. If you cannot identify the session safely, leave other sessions alone and report the uncertainty.
