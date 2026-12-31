# Choose capabilities for each step

Call capabilities with job set to all for current IDs. Only the live list and permissions on this connection confirm availability. Keep all required IDs together in require and specify their values on both the preview and the run. Stop if no option qualifies.

Use search to find sources, scrape to read a page and a sandbox to run a supplied command. Coming and Documentation only entries offer no operation here.

## scrape

- Change tracking — Documentation only
- Clean HTML — scrape
- Fields by CSS selector — scrape
- Historical snapshot — scrape
- Image URLs — scrape
- JSON by schema — Documentation only
- JavaScript rendering — Documentation only
- Markdown + links — scrape
- Page text — scrape
- Raw HTML — scrape
- Screenshot — scrape

## search

- Country — search
- Exclude domains — search
- Historical snapshot — search
- Include domains — search
- Published after — search
- Published before — search
- Recent results — search
- Safe search — search
- Web search — search

## sandbox

- Environment variables — sandbox
- Extend a session — sandbox_open
- GPU compute — Documentation only
- Input files — sandbox
- Machine size — sandbox
- Network isolation — sandbox_open
- Node 22 — sandbox
- Node — sandbox
- Persistent sessions — sandbox_open
- Preview URLs — sandbox_open
- Python 3.12 — sandbox
- Python — sandbox
- Run code — sandbox
- Sandbox snapshots — Documentation only

## browser

- Browser session — Coming
- Captcha solving — Coming
- Country — Coming
- Live view — Coming
- Page size — Coming
- Stays open — Coming

## documents

- Chosen pages — Coming
- Tables as HTML — Coming
- Text by page — Coming

## Agent harnesses

Check harness_capabilities for allowed workflows, then use harness_plan to preview one. If only preview_delegation is available, use sample labels with no task, files or keys. A sample never starts a task. Stop if execution is unavailable. Never substitute a sandbox for delegated work.
