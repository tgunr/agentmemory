---
type: Observation
title: web-scraping skill definition retrieved via skill_view
description: skill_view returned metadata and workflow for authenticated scraping and file download
resource: agentmemory://observation/obs_mx97m34p_3c571c7ceb3c
tags: ["web scraping", "authenticated file download", "Cloudflare bypass", "Playwright Chrome user data directory", "computer-use", "observation"]
timestamp: 2026-12-04T16:40:10.585703+00:00
source: agentmemory
session_id: 20261204_104002_9430c4
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full web-scraping skill definition. It establishes that browser_exec is unsuitable for downloads on Cloudflare-protected sites and documents the validated Playwright-with-Chrome-profile workflow, preceded by a manual computer_use login to establish the Cloudflare clearance cookie. This is the reference approach for authenticated scraping and file download tasks.

## Facts
- Skill name: web-scraping, version 0.1.0, author: Hermes Agent (learned from session), license: MIT
- browser_exec cannot download files on Cloudflare-protected sites — curl/requests get HTTP 403 via TLS fingerprint check, and JS evaluation times out on heavy pages (1000+ element AX trees)
- Recommended approach: Playwright + Chrome profile launching headless Chromium with ~/.Chrome/Default user data directory, inheriting cookies/sessions and passing Cloudflare JS challenge automatically
- Validated workflow: computer_use login (user types password) → close GUI browser → Playwright with Chrome user data dir for crawl, paginate, extract URLs, and trigger downloads via page.on("download") handler
- State is persisted to JSON for resume across runs; if Playwright unavailable, fall back to browser_exec for enumeration only, then manual download
- Related skills: computer-use, dogfood; tags: scraping, authenticated, download, browser, files

## Concepts
- web scraping
- authenticated file download
- Cloudflare bypass
- Playwright Chrome user data directory
- computer-use

_Importance: 5 · Confidence: 1_
