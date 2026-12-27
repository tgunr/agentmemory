---
type: discovery
title: Web Scraping Skill Documentation Retrieved
description: skill_view returned capabilities for the web-scraping skill
resource: agentmemory://observation/obs_mx9cvbck_e4ea5a5b26f9
tags: ["web scraping", "authenticated scraping", "Playwright", "Cloudflare bypass", "browser automation", "discovery"]
timestamp: 2026-12-04T19:07:19.220683+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned detailed documentation for the web-scraping skill, establishing Playwright with a Chrome user data directory as the validated approach for authenticated scraping and file downloads on Cloudflare-protected sites. It documents tool trade-offs and a resume-capable workflow state persisted to JSON.

## Facts
- Skill name: web-scraping, version 0.1.0, author: Hermes Agent (learned from session)
- Description: Scrape login-walled sites and download files behind auth
- Tags: scraping, authenticated, download, browser, files
- Related skills: computer-use, dogfood
- Critical limitation: browser_exec cannot download files on Cloudflare-protected sites; curl/requests get HTTP 403, JS evaluation times out on heavy pages (1000+ element AX trees)
- Recommended approach: Playwright + Chrome profile using ~/.Chrome/Default user data directory, inheriting cookies/sessions and passing Cloudflare JS challenge automatically
- Validated workflow: login via computer_use (user types password) → close GUI browser → Playwright with Chrome user data directory for crawl, paginate, extract URLs, and trigger downloads via page.on("download")
- Fallback: browser_exec for enumeration only; hand download URLs to user for manual download if Playwright unavailable

## Concepts
- web scraping
- authenticated scraping
- Playwright
- Cloudflare bypass
- browser automation

_Importance: 5 · Confidence: 1_
