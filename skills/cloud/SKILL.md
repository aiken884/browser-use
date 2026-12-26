---
name: cloud
description: >
  Build on Browser Use Cloud, the hosted API and SDK (V4): stealth cloud browsers you drive over CDP with
  Playwright or Puppeteer, and hosted agents that take a task and return a result. Use for browser-use-sdk
  (Python or TypeScript), the Cloud REST API, X-Browser-Use-API-Key, cdpUrl, liveUrl, profiles and profile sync,
  proxies, CAPTCHAs, recordings, workspaces, structured output, webhooks, 1Password, n8n, Cloud MCP, EU region,
  HIPAA, zero data retention, pricing and limits, or moving from API V2 or V3. Not for the open-source Python
  library (use open-source) or for driving a browser from the shell (use browser-use).
allowed-tools: Read, WebFetch(domain:docs.browser-use.com)
---

# Browser Use Cloud (API V4)

- **Cloud browser:** your code or your agent decides each step. Create it, connect over CDP, stop it.
- **Agent run:** you send a task, a hosted agent does it and returns the result.

## Setup

- `pip install browser-use-sdk playwright` or `npm i browser-use-sdk playwright-core`. No `playwright install`. The npm package `browser-use` is not ours.
- Import from `browser_use_sdk.v4` or `browser-use-sdk/v4`, never the package root. TypeScript has the same methods in camelCase: `client.browsers.create({ timeout: 15 })`, `client.runs.waitForCompletion(id)`.
- The SDK reads `BROWSER_USE_API_KEY`. Reuse the project's key, or create one: https://cloud.browser-use.com/settings?tab=api-keys&new=1. Keep it on the server, out of prompts, logs and git.
- EU: a key from https://cloud.eu.browser-use.com and `base_url="https://api.eu.browser-use.com/api/v4"` (`baseUrl`).
- REST: `https://api.browser-use.com/api/v4`, header `X-Browser-Use-API-Key` with the raw key.

## Cloud browser

```python
from browser_use_sdk.v4 import BrowserUse
from playwright.sync_api import sync_playwright

with BrowserUse() as client:
    session = client.browsers.create(timeout=15)  # minutes, the longest it can run and bill
    try:
        if not session.cdp_url:
            raise RuntimeError("No CDP URL: a restricted key needs a ticket")
        with sync_playwright() as p:
            browser = p.chromium.connect_over_cdp(session.cdp_url)
            page = browser.contexts[0].new_page()
            page.goto("https://example.com")
            print(page.title())
    finally:
        client.browsers.stop(session.id)
```

- **Always stop it.** Closing Playwright or CDP does not stop the browser or its billing. REST: `PATCH /browsers/{id}` with `{"action":"stop"}`.
- **Use the CDP URL unchanged and treat it as a secret.** Never build it from the browser ID, cut its query or log it. Playwright's connection error prints it. The live URL also gives full control.
- Puppeteer: `connect({ browserWSEndpoint: cdpUrl })`. In version 24, `browserURL` drops the query and gets a 401. Selenium cannot attach.
- Use `contexts[0]`. A new context has no profile cookies.

## Agent run

```python
from browser_use_sdk.v4 import BrowserUse

with BrowserUse() as client:
    run = client.runs.create("Open https://example.com and return the page title", max_cost_usd=1)
    try:
        done = client.runs.wait_for_completion(run.id, timeout=600)
    except BaseException:
        client.runs.cancel(run.id)  # a local timeout does not stop the run
        raise
    if done.status.value != "completed":
        raise RuntimeError(done.error or done.status.value)
    print(done.result)
```

- `completed` means the agent finished, not that it succeeded: check the result. For JSON pass `output_schema` and read `done.output`.
- `max_cost_usd` covers model and search, not browser time or proxy. New API sessions default to $25.
- Omit `model` for the project default. Follow up with `session_id=run.session_id`. The browser closes about 2 minutes after the last run.
- After an unclear create error, list runs or browsers before you retry, or you may pay twice.

## Read the page you need

Paths are under `https://docs.browser-use.com/cloud/`. Full index: https://docs.browser-use.com/llms.txt

| Need | Page |
|---|---|
| Complete browser scripts, Puppeteer, TypeScript | `browser/quickstart.md` |
| Timeout, screen, all browser fields | `browser/settings.md` |
| Saved logins, profile sync, 2FA | `browser/sticky-identity.md` |
| Proxy country, new IP, own proxy | `browser/proxies.md` |
| CAPTCHAs | `browser/captcha-handling.md` |
| Live view, recording | `browser/live-preview.md` |
| Allow or block domains | `browser/network-policies.md` |
| Models | `agent/models.md` |
| JSON output, judge | `agent/structured-output.md` |
| Follow-ups, human takeover | `agent/sessions.md` |
| Files, rerunnable scripts | `agent/workspaces.md` |
| Progress events (V4 has no webhooks) | `agent/observability.md` |
| Site passwords, 1Password | `guides/secrets.md`, `guides/1password.md` |
| Restricted keys, CDP tickets | `guides/restricted-api-keys.md` |
| Prices, credits | `guides/billing.md` |
| Parallel browsers, 429 | `guides/concurrency.md` |
| MCP, n8n | `guides/mcp-server.md`, `tutorials/integrations/n8n.md` |
| EU, HIPAA, zero retention | `eu-deployment.md`, `hipaa.md`, `zero-data-retention.md` |
| Errors | `faq.md` |
| V2 or V3 code, webhooks | `legacy/migrate-v2-to-v4.md`, `api-v2-overview.md`, `api-reference.md`, `guides/webhooks.md` |

## Feedback

After an integration works or fails, send one report without user data, keys or signed URLs: `guides/feedback.md`. If your user must approve it first, show them the command.
