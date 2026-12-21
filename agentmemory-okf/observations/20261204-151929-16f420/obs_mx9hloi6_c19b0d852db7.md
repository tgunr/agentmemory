---
type: discovery
title: Loaded web-scraping skill for authenticated downloads
description: Skill documentation retrieved via skill_view; content truncated after Phase 1 reconnaissance
resource: agentmemory://observation/obs_mx9hloi6_c19b0d852db7
tags: ["web scraping", "authenticated file download", "Cloudflare TLS fingerprinting", "Playwright browser automation", "Chrome user data directory", "browser_exec", "computer-use", "page.on download event", "discovery"]
timestamp: 2026-12-04T21:19:47.790446+00:00
source: agentmemory
session_id: 20261204_151929_16f420
importance: 7
confidence: 1
---
# Summary

The agent loaded the web-scraping skill documentation for authenticated scraping and file downloads. The key finding is that browser-based exploration is insufficient for downloads on Cloudflare sites, while Playwright driving an existing Chrome profile is the validated approach. This matters because it defines a concrete workflow and fallback for login-walled scraping and downloads.

## Facts
- web-scraping skill version 0.1.0, author Hermes Agent, MIT license, platforms linux/macOS/windows, tags scraping/authenticated/download/browser/files.
- Purpose: scrape login-walled sites and download files behind authentication; not for public-site scraping without login, price tracking alerts, QA/bug hunting, or one-off page content reads.
- browser_exec works for exploration and DOM extraction but cannot download files on Cloudflare-protected sites because curl/requests get 403 from Cloudflare TLS-fingerprint checks, and browser_exec JS evaluation times out on heavy pages with 1000+ element accessibility trees.
- Tool matrix: computer_use is for user-observed login/interactive sites but slow and not for downloads; browser_exec is for page exploration, DOM extraction, link discovery, and category enumeration but cannot download on Cloudflare-protected sites; Playwright plus a Chrome profile is the working full scrape/download approach; curl/wget/requests work for downloads with working cookies only when the site is not Cloudflare-protected.
- Playwright with Chrome launches headless Chromium using the real ~/.Chrome/Default user data directory, inheriting cookies/sessions and passing Cloudflare JS challenges automatically; it can navigate, extract DOM, and trigger downloads via page.on("download"), but requires Chrome installed and a profile that already visited the site to establish the Cloudflare clearance cookie.
- On homemadetools.net, curl/wget/requests are blocked by Cloudflare with HTTP 403 and an "Attention Required!" page; do not use them without confirming no Cloudflare protection.
- Recommended validated workflow: login with computer_use while the user types their password to establish Cloudflare clearance in the Chrome profile, close the GUI browser, then use Playwright with the Chrome user data directory for all subsequent work: crawl categories, paginate, extract plan URLs, extract download IDs, and trigger file downloads via page.on("download"); persist state to JSON for resume across runs.
- Fallback if Playwright is unavailable: use browser_exec for everything except downloads, enumerate download URLs, then hand URLs to the user for manual download or find another method.

## Concepts
- web scraping
- authenticated file download
- Cloudflare TLS fingerprinting
- Playwright browser automation
- Chrome user data directory
- browser_exec
- computer-use
- page.on download event
- JSON state resume

## Files
- `~/.Chrome/Default`

_Importance: 7 · Confidence: 1_
