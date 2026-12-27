---
type: discovery
title: web-scraping skill definition retrieved
description: skill_view returned documented workflow for authenticated scraping and file downloads
resource: agentmemory://observation/obs_mudz3p59_7f61a5dc8763
tags: ["web scraping", "Playwright Chrome profile authentication", "Cloudflare TLS fingerprint bypass", "browser automation", "discovery"]
timestamp: 2026-09-23T10:41:39.593682+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 6
confidence: 1
---
# Summary

The agent viewed the web-scraping skill definition, which documents a validated workflow for scraping login-walled sites and downloading files behind authentication. The skill emphasizes that browser_exec and curl fail on Cloudflare-protected sites, and recommends Playwright with a real Chrome user data directory to inherit Cloudflare clearance cookies, with computer_use used only for initial interactive login.

## Facts
- Skill name: web-scraping, version 0.1.0, author: Hermes Agent, license: MIT
- Tags: scraping, authenticated, download, browser, files
- Related skills: computer-use, dogfood
- Critical finding: browser_exec cannot download files on Cloudflare-protected sites; curl/requests get 403, JS evaluation times out on heavy pages
- Recommended approach: Playwright + Chrome profile using ~/.Chrome/Default user data directory to inherit cookies and Cloudflare clearance
- Validated workflow: login via computer_use → close GUI browser → Playwright for crawl, pagination, DOM extraction, and downloads via page.on("download")
- State is persisted to JSON for resume across runs
- Fallback: browser_exec for URL enumeration if Playwright is unavailable

## Concepts
- web scraping
- Playwright Chrome profile authentication
- Cloudflare TLS fingerprint bypass
- browser automation

## Files
- `web-scraping`

_Importance: 6 · Confidence: 1_
