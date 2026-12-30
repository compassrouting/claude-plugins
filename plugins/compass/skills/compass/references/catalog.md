# Compass capability index

<!-- Generated from the Compass capability catalog. -->

Start with the result you need. Give each repeatable step its own stable `function` so you can switch providers independently.

For research, use `search` to discover sources and `scrape` to read the selected URL. Name the two workflows separately, such as `discover-pages` and `read-page`.

Check `tools/list` and `capabilities({"job":"all"})` on the intended connection. The catalog can change between releases. Only the live server can confirm access and availability.

Check the IDs for one step together with `require`. Keep required values and IDs together in the preview and execution. Stop if no route qualifies.

For example, `capabilities({"require":["scrape.include_links","scrape.include_html"]})` checks whether the same page request can return both links and clean HTML.

For app code, `GET /v1/capabilities` provides the current HTTP request examples. The CLI and MCP share tool names. Sessions need a persistent MCP connection. Share only authorized inputs. Get approval before changing shared settings. Requested runs may incur charges.

## scrape

| Result or setting | Capability ID | MCP / CLI tool | HTTP path |
| --- | --- | --- | --- |
| Change tracking | `scrape.changes` | Documentation only | — |
| Clean HTML | `scrape.include_html` | `scrape` | `/v1/scrape` |
| Fields by CSS selector | `scrape.css_selectors` | `scrape` | `/v1/scrape` |
| Historical snapshot | `scrape.snapshot_as_of` | `scrape` | `/v1/scrape` |
| Image URLs | `scrape.include_images` | `scrape` | `/v1/scrape` |
| JSON by schema | `scrape.schema` | Documentation only | — |
| JavaScript rendering | `scrape.render_js` | Documentation only | — |
| Markdown + links | `scrape.include_links` | `scrape` | `/v1/scrape` |
| Page text | `scrape.page` | `scrape` | `/v1/scrape` |
| Raw HTML | `scrape.include_raw_html` | `scrape` | `/v1/scrape` |
| Screenshot | `scrape.include_screenshot` | `scrape` | `/v1/scrape` |

## search

| Result or setting | Capability ID | MCP / CLI tool | HTTP path |
| --- | --- | --- | --- |
| Country | `search.country` | `search` | `/v1/search` |
| Exclude domains | `search.exclude_domains` | `search` | `/v1/search` |
| Historical snapshot | `search.snapshot_as_of` | `search` | `/v1/search` |
| Include domains | `search.include_domains` | `search` | `/v1/search` |
| Published after | `search.start_date` | `search` | `/v1/search` |
| Published before | `search.end_date` | `search` | `/v1/search` |
| Recent results | `search.recency` | `search` | `/v1/search` |
| Safe search | `search.safe_search` | `search` | `/v1/search` |
| Web search | `search.web` | `search` | `/v1/search` |

## sandbox

| Result or setting | Capability ID | MCP / CLI tool | HTTP path |
| --- | --- | --- | --- |
| Environment variables | `sandbox.env` | `sandbox` | `/v1/sandbox` |
| Extend a session | `sandbox.lifetime` | `sandbox_open` | `/v1/sandboxes` |
| GPU compute | `sandbox.gpu` | Documentation only | — |
| Input files | `sandbox.files` | `sandbox` | `/v1/sandbox` |
| Machine size | `sandbox.size` | `sandbox` | `/v1/sandbox` |
| Network isolation | `sandbox.isolated` | `sandbox_open` | `/v1/sandboxes` |
| Node.js 22 | `sandbox.node22` | `sandbox` | `/v1/sandbox` |
| Node.js | `sandbox.node` | `sandbox` | `/v1/sandbox` |
| Persistent sessions | `sandbox.session` | `sandbox_open` | `/v1/sandboxes` |
| Preview URLs | `sandbox.ports` | `sandbox_open` | `/v1/sandboxes` |
| Python 3.12 | `sandbox.python3.12` | `sandbox` | `/v1/sandbox` |
| Python | `sandbox.python` | `sandbox` | `/v1/sandbox` |
| Run code | `sandbox.run` | `sandbox` | `/v1/sandbox` |
| Sandbox snapshots | `sandbox.snapshots` | Documentation only | — |

## browser

| Result or setting | Capability ID | MCP / CLI tool | HTTP path |
| --- | --- | --- | --- |
| Browser session | `browser.session` | Coming | — |
| Captcha solving | `browser.captchas` | Coming | — |
| Country | `browser.proxy_country` | Coming | — |
| Live view | `browser.live_view` | Coming | — |
| Page size | `browser.viewport` | Coming | — |
| Stays open | `browser.keep_alive` | Coming | — |

## documents

| Result or setting | Capability ID | MCP / CLI tool | HTTP path |
| --- | --- | --- | --- |
| Chosen pages | `documents.pages` | Coming | — |
| Tables as HTML | `documents.tables` | Coming | — |
| Text by page | `documents.text` | Coming | — |

## Agent harnesses

When `harness_capabilities` appears in the live tool list, use it to discover the project’s allowed workflows and labels. Check all required labels together. Preview one matching workflow with `harness_plan`. Stop at the preview when `execution` is false. The HTTP equivalents are `POST /v1/harnesses/capabilities` and `POST /v1/harnesses/plan`.

Without a configured workflow catalog, look for `preview_delegation`. The sample catalog and routes use `POST /v1/harnesses/sample`. Send no task text or files. Mark results as illustrative with execution disabled. For requested runs, stop and check **Agent harnesses** in the Compass dashboard for access. Never substitute a sandbox route or sandbox task.
