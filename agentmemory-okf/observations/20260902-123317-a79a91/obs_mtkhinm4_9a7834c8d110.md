---
type: discovery
title: Viewed web-scraping skill definition for authenticated downloads
description: skill_view tool returned skill documentation
resource: agentmemory://observation/obs_mtkhinm4_9a7834c8d110
tags: ["web scraping", "authenticated scraping", "Cloudflare bypass", "Playwright browser automation", "computer-use", "discovery"]
timestamp: 2026-09-02T19:24:05.256258+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

The agent retrieved the web-scraping skill documentation, which details how to scrape login-walled websites and download protected files. It establishes that browser_exec and curl are ineffective against Cloudflare protection, recommending instead Playwright launched with a real Chrome profile to inherit session cookies and bypass TLS fingerprinting. The skill outlines a phased workflow beginning with reconnaissance and tool selection before authenticated scraping.

## Facts
- Skill name: web-scraping, version 0.1.0, author: Hermes Agent
- Description: Scrape login-walled sites and download files behind auth
- Tags: scraping, authenticated, download, browser, files; related skills: computer-use, dogfood
- Critical finding: browser_exec cannot download files on Cloudflare-protected sites due to TLS fingerprint 403s and JS timeouts on heavy pages
- Recommended approach: Playwright with Chrome user data directory (~/.Chrome/Default) to inherit cookies and pass Cloudflare challenges
- Validated workflow: computer_use for manual login → close GUI → Playwright for crawl, pagination, DOM extraction, and page.on("download") file downloads
- curl/wget/requests get HTTP 403 "Attention Required!" on Cloudflare-protected sites like homemadetools.net

## Concepts
- web scraping
- authenticated scraping
- Cloudflare bypass
- Playwright browser automation
- computer-use

## Files
- `skill:web-scraping`

_Importance: 5 · Confidence: 1_
