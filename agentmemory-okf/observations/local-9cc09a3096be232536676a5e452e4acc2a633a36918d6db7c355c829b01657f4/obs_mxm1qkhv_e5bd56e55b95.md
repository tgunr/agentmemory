---
type: Observation
title: Skill view: web-scraping
description: viewed skill documentation for authenticated web scraping and file download
resource: agentmemory://observation/obs_mxm1qkhv_e5bd56e55b95
tags: ["web scraping authenticated sites", "Cloudflare bypass", "Playwright Chrome profile", "browser automation download", "observation"]
timestamp: 2026-12-13T16:16:42.307072+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

Viewed the web-scraping skill documentation which outlines a validated workflow for scraping authenticated, Cloudflare-protected sites. The key recommendation is using computer_use for interactive login to establish Cloudflare clearance in a Chrome profile, then Playwright with that profile for crawling and file downloads via page.on("download"). Direct curl/requests are blocked by Cloudflare TLS fingerprinting.

## Facts
- Skill name: web-scraping, version 0.1.0, author: Hermes Agent
- Description: Scrape login-walled sites and download files behind auth
- Tags: scraping, authenticated, download, browser, files
- Related skills: computer-use, dogfood
- Critical finding: browser_exec cannot download files on Cloudflare-protected sites due to TLS fingerprint 403 and JS evaluation timeouts
- Recommended approach: computer_use for login → Playwright with Chrome user data directory (~/.Chrome/Default) for scrape+download
- curl/wget/requests blocked by Cloudflare on homemadetools.net with HTTP 403

## Concepts
- web scraping authenticated sites
- Cloudflare bypass
- Playwright Chrome profile
- browser automation download

## Files
- `web-scraping`

_Importance: 5 · Confidence: 1_
