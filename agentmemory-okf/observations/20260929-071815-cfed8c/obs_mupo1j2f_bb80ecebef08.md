---
type: discovery
title: web-scraping skill: authenticated scraping and file download workflow
description: skill_view returned detailed documentation for the web-scraping skill (v0.1.0)
resource: agentmemory://observation/obs_mupo1j2f_bb80ecebef08
tags: ["web scraping", "authenticated scraping", "Playwright Chrome profile", "Cloudflare bypass", "browser automation", "discovery"]
timestamp: 2026-10-01T15:05:16.740188+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 5
confidence: 1
---
# Summary

Viewed the web-scraping skill documentation, which codifies lessons from a HomemadeTools session. The key architectural decision is that Playwright with a real Chrome user profile is the only reliable tool for authenticated scraping plus file downloads on Cloudflare-protected sites, while browser_exec is limited to exploration and DOM extraction. computer_use is reserved for the interactive login step.

## Facts
- Skill name: web-scraping, version 0.1.0, author: Hermes Agent (learned from session), license: MIT
- Purpose: scrape login-walled sites and download files behind authentication
- Tags: scraping, authenticated, download, browser, files; related skills: computer-use, dogfood
- Critical finding: browser_exec cannot download files on Cloudflare-protected sites — curl/requests get HTTP 403 via TLS fingerprint check, and CDP download handlers are unreliable
- Recommended approach: Playwright + Chrome profile using ~/.Chrome/Default user data directory, inheriting cookies/sessions and passing Cloudflare JS challenge automatically
- Validated workflow: login via computer_use (user types password) → close GUI browser → Playwright with Chrome profile for crawl/paginate/extract/download via page.on("download")
- Fallback: use browser_exec for enumeration only, then hand download URLs to user for manual download
- State is persisted to JSON for resume across runs

## Concepts
- web scraping
- authenticated scraping
- Playwright Chrome profile
- Cloudflare bypass
- browser automation

## Files
- `~/.Chrome/Default`

_Importance: 5 · Confidence: 1_
