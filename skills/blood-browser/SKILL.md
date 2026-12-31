---
name: blood-browser
description: "Blood Browser: a 26 MB Chromium-free headless browser CLI and MCP server (written in Blood). Use to fetch JavaScript-rendered pages, get clean Markdown/HTML/text, take full-page screenshots or PDFs, extract structured data with CSS selectors, crawl with a worker pool, or drive a page with CDP/Playwright/Puppeteer/WebDriver."
---

# Blood Browser

`blood-browser` (v0.1.x, installed globally + `~/.local/bin/blood-browser`) runs its own JS interpreter and DOM — no Chromium needed. Pre-alpha; its TLS is unaudited and CDP/WebDriver are partial. Use test data and keep any listener private (127.0.0.1). Local files and private networks are off by default (`--allow-private-networks` to opt in). Only looks at pages you are allowed to fetch.

## Quick commands

```sh
blood-browser markdown URL                 # clean Markdown for agents
blood-browser text URL                     # plain visible text
blood-browser html URL                     # HTML after JS has run
blood-browser links URL                    # JSON list of links
blood-browser metadata URL                 # title/description/og JSON
blood-browser tables URL --format csv      # tables as JSON/CSV
blood-browser screenshot URL --full-page -o page.png
blood-browser pdf URL -o page.pdf
blood-browser render URL --outputs markdown,html   # one page load, several formats
blood-browser extract URL --wait-for '#shelf.ready' --spec '{"items":{"selector":"li","all":true,"fields":{"name":"a"}}}' -o out.json
blood-browser eval URL --script 'document.title'
blood-browser run FILE.js                  # scripted page session
blood-browser doctor                       # host check
blood-browser reference                    # env + job error codes as JSON
```

`--html "<literal html>"` renders literal HTML; URLs default to `https://` (`http://` only for localhost). `--no-js` disables JavaScript. `--wait-for SELECTOR` waits for a ready marker; `--allow-origin`/`--search-url` restrict network; `--download-dir` enables downloads.

## Agents and automation

- MCP stdio (wired into OpenCode as `blood-browser`): `blood-browser mcp [--tools goto,tree,...] [--secret NAME=URL] [--download-dir DIR]`. All tools when `--tools` omitted.
- HTTP MCP: `blood-browser serve --mcp [--port 9222] [--token TOKEN]` (Streamable HTTP at `/mcp`, loopback only).
- CDP for Playwright/Puppeteer: `blood-browser serve --cdp --port 9222` → `chromium.connectOverCDP('http://127.0.0.1:9222')`.
- WebDriver: `blood-browser serve --webdriver`.
- Worker pool HTTP service: `blood-browser serve` (supervisor replaces crashed/timed-out workers).
- `blood-browser agent` browses interactively or runs one task.

## Gotchas

- Heavier JS than Chromium on some sites; no audio/video playback; visual-regression tests needing Chrome pixels should keep Chromium.
- `extract` `all:true` finds every match; pair names and prices inside each item, never by position. Missing values come back `null`.
- When adapting Playwright, replace `chromium.launch()` with `chromium.connectOverCDP(...)`; test trusted assertions before relying on it.
- Blood language itself: `blood` CLI, skill `blood`; the browser source is `github.com/context-dot-dev/blood-browser`.
