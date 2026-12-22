---
type: Observation
title: web-scraping skill documentation retrieved via skill_view
description: skill_view for skill name: web-scraping
resource: agentmemory://observation/obs_mx9io7xx_1f172fc3cf52
tags: ["web scraping", "authenticated scraping", "Playwright Chrome profile", "Cloudflare bypass", "browser_exec limitation", "observation"]
timestamp: 2026-12-04T21:49:45.909480+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 3
confidence: 1
---
# Summary

A skill_view call retrieved the web-scraping skill documentation, which details how to scrape authenticated sites and download files. The key technical finding is that browser_exec fails on Cloudflare-protected sites for downloads, and the validated solution is Playwright launching headless Chromium with a real Chrome user profile to inherit Cloudflare clearance cookies.

## Facts
- Skill name: web-scraping, version 0.1.0, author: Hermes Agent
- Description: Scrape login-walled sites and download files behind auth
- Tags: scraping, authenticated, download, browser, files; related skills: computer-use, dogfood
- browser_exec cannot download files on Cloudflare-protected sites (403 via curl/requests, JS timeout on 1000+ element pages)
- Recommended approach: Playwright with Chrome user data directory (~/.Chrome/Default) inheriting cookies/sessions, passes Cloudflare JS challenge, uses page.on("download") handler
- Validated workflow: computer_use for login → close GUI browser → Playwright for crawl, paginate, extract URLs, trigger downloads; state persisted to JSON for resume
- curl/wget/requests blocked by Cloudflare on homemadetools.net with HTTP 403 "Attention Required!" page

## Concepts
- web scraping
- authenticated scraping
- Playwright Chrome profile
- Cloudflare bypass
- browser_exec limitation

_Importance: 3 · Confidence: 1_
