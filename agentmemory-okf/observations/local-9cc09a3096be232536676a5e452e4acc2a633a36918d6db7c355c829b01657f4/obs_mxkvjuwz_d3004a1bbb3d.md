---
type: FileRead
title: Read web-scraping skill for authenticated downloads
description: Skill documentation for login-walled scraping and file downloads
resource: agentmemory://observation/obs_mxkvjuwz_d3004a1bbb3d
tags: ["web scraping", "authenticated scraping", "Cloudflare bot protection", "Playwright browser automation", "Chrome user data directory", "file downloads", "fileread"]
timestamp: 2026-12-12T20:35:45.347073+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 7
confidence: 1
---
# Summary

The agent read the web-scraping skill to understand how to scrape authenticated sites and download files. The key guidance is that browser_exec alone is insufficient for Cloudflare-protected downloads, and Playwright with an existing Chrome profile is the recommended approach. This matters because it defines a reliable workflow and fallback for authenticated file retrieval.

## Facts
- Read /Users/davec/.hermes/skills/productivity/web-scraping/SKILL.md, describing the web-scraping skill version 0.1.0 for scraping login-walled sites and downloading files behind authentication.
- The skill states that browser_exec can explore pages and extract DOM/links but cannot download files on Cloudflare-protected sites; curl/requests receive HTTP 403 with an Attention Required page.
- Recommended validated workflow: login with computer_use while the user watches, close the GUI browser, then use Playwright with the real Chrome user data directory (~/.Chrome/Default) to crawl categories, extract download IDs, and trigger downloads via page.on("download").
- Playwright requires Chrome to be installed and an existing Chrome profile that has already visited the site so the Cloudflare clearance cookie exists; state should be persisted to JSON for resume across runs.
- Fallback: if Playwright is unavailable, use browser_exec to enumerate download URLs and hand those URLs to the user for manual download or another method.
- The tool output was truncated after Phase 1 reconnaissance, so later sections are not available in this observation.

## Concepts
- web scraping
- authenticated scraping
- Cloudflare bot protection
- Playwright browser automation
- Chrome user data directory
- file downloads

## Files
- `/Users/davec/.hermes/skills/productivity/web-scraping/SKILL.md`

_Importance: 7 · Confidence: 1_
