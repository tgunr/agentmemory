---
type: discovery
title: Scrapling scraping skill documentation loaded
description: Skill metadata for stealth browser web scraping and Cloudflare bypass
resource: agentmemory://observation/obs_mxkw9lgb_2f04dd4caa77
tags: ["Web Scraping", "Browser Automation", "Cloudflare bypass", "Stealth browsing", "Spider framework", "CLI extraction", "Python fetchers", "discovery"]
timestamp: 2026-12-12T20:55:46.139025+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 2
confidence: 1
---
# Summary

A skill_view call returned the Scrapling skill documentation. It provides installation and API details for scraping static, JS-rendered, and Cloudflare-protected pages plus multi-page crawling. This matters because it gives the agent a fallback scraping method when web_extract is insufficient and includes legal and Terms of Service constraints.

## Facts
- Skill name scrapling, version 1.0.0, author FEUAZUR, license MIT; description is scraping sites with stealth browsing and Cloudflare bypass.
- Tags are Web Scraping, Browser, Cloudflare, Stealth, Crawling, Spider; related skills are duckduckgo-search and domain-intel; homepage is https://github.com/D4Vinci/Scrapling.
- Platforms are linux, macos, windows; prerequisites are commands scrapling and python.
- Install with pip install "scrapling[all]" then scrapling install; minimal HTTP-only install is pip install scrapling; browser-automation-only install is pip install "scrapling[fetchers]" then scrapling install.
- Fetching strategies: HTTP via Fetcher or FetcherSession for static pages, APIs, and fast bulk requests; Dynamic via DynamicFetcher or DynamicSession for JS-rendered content and SPAs; Stealth via StealthyFetcher or StealthySession for Cloudflare and anti-bot protected sites; Spider for multi-page crawling with link following.
- CLI examples include scrapling extract get URL output.md, optionally with --css-selector and --impersonate chrome; scrapling extract fetch for JS-rendered pages with --css-selector, --disable-resources, and --network-idle; scrapling extract stealthy-fetch URL output.html with --solve-cloudflare, --block-webrtc, and --hide-canvas; and scrapling extract post URL output.json with --json.
- Output format is determined by file extension: .html raw HTML, .md Markdown, .txt plain text, .json or .jsonl JSON.
- Python usage includes from scrapling.fetchers import Fetcher, Fetcher.get for a single request, page.css for selectors such as .quote .text::text with getall, and FetcherSession for persistent cookies.
- The skill is for educational and research purposes only; users must comply with local and international data scraping laws and respect website Terms of Service.
- Use the skill when scraping static HTML, JS-rendered pages, Cloudflare Turnstile or bot detection, multi-page crawling, or when the built-in web_extract tool does not return needed data.
- The captured skill content is truncated after the Python FetcherSession example.

## Concepts
- Web Scraping
- Browser Automation
- Cloudflare bypass
- Stealth browsing
- Spider framework
- CLI extraction
- Python fetchers

_Importance: 2 · Confidence: 1_
