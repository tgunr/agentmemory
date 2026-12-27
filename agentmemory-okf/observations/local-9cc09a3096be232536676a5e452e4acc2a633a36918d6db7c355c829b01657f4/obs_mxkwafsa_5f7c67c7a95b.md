---
type: FileRead
title: Playwright + Chrome profile pattern for Cloudflare-protected scraping
description: Loaded web-scraping skill reference for crawling and downloading files behind anti-bot protection
resource: agentmemory://observation/obs_mxkwafsa_5f7c67c7a95b
tags: ["Playwright browser automation", "Cloudflare cf_clearance cookie bypass", "persistent Chrome user data profile", "web scraping / file download", "fileread"]
timestamp: 2026-12-12T20:56:25.450364+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 6
confidence: 1
---
# Summary

The agent loaded the web-scraping skill reference to capture the validated Playwright-plus-real-Chrome-profile approach for sites behind Cloudflare protection that require both crawling and file downloads. This documents a reusable browser-automation workaround that avoids HTTP/TLS blocking and JS-eval timeouts.

## Facts
- Validated pattern (2026-08-19, HomemadeTools.net): launch persistent headless Chromium using the real Chrome user data directory so it inherits cookies and the Cloudflare cf_clearance cookie established via GUI login.
- curl/requests/wget get HTTP 403 with Cloudflare "Attention Required!" page due to TLS fingerprint mismatch; browser_exec Runtime.evaluate times out on heavy pages with 1000+ accessibility tree elements; computer_use is not viable for bulk scraping.
- Use playwright.sync_api sync_playwright().start() with chromium.launch_persistent_context(user_data_dir=..., executable_path=..., headless=True, args=[...], viewport, user_agent).
- Chrome paths: macOS /Applications/Google Chrome.app/Contents/MacOS/Google Chrome; Linux /usr/bin/google-chrome or /usr/bin/chromium. Default macOS profile: ~/Library/Application Support/Google/Chrome/Default.
- The scraper does not handle login; the user must have logged in via GUI Chrome at least once to establish cf_clearance.
- --disable-extensions reduces accessibility tree size; file downloads triggered via page.on("download") handler; DOM extracted via page.evaluate() to avoid AX tree timeouts.

## Concepts
- Playwright browser automation
- Cloudflare cf_clearance cookie bypass
- persistent Chrome user data profile
- web scraping / file download

## Files
- `references/playwright-chrome-profile.md`

_Importance: 6 · Confidence: 1_
