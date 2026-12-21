---
type: Observation
title: web-scraping skill: login-walled scraping and file download
description: Viewed skill definition for authenticated web scraping and downloads
resource: agentmemory://observation/obs_mue16sq6_08aa934a0b97
tags: ["web scraping", "authenticated scraping", "Cloudflare protection", "Playwright Chrome user data directory", "file download automation", "observation"]
timestamp: 2026-09-23T11:40:03.436209+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 3
confidence: 1
---
# Summary

The agent viewed the web-scraping skill, which documents how to scrape login-walled sites and download files behind authentication. It establishes that browser_exec and curl are unreliable for Cloudflare-protected downloads, and recommends Playwright with a Chrome user data directory after a manual login via computer_use establishes the Cloudflare clearance cookie.

## Facts
- Skill name: web-scraping, version 0.1.0, author: Hermes Agent (learned from session)
- Description: Scrape login-walled sites and download files behind auth
- Tags: scraping, authenticated, download, browser, files
- Related skills: computer-use, dogfood
- Platforms: linux, macos, windows
- Critical finding: browser_exec cannot download files on Cloudflare-protected sites due to TLS fingerprint 403 and JS eval timeouts on heavy pages
- Recommended approach: Playwright + Chrome profile using ~/.Chrome/Default user data directory, inheriting cookies/sessions and passing Cloudflare JS challenge
- Validated workflow: login via computer_use to establish CF clearance, then Playwright for crawl, pagination, DOM extraction, and page.on("download") file downloads
- curl/wget/requests blocked by Cloudflare on homemadetools.net with HTTP 403 "Attention Required!"

## Concepts
- web scraping
- authenticated scraping
- Cloudflare protection
- Playwright Chrome user data directory
- file download automation

## Files
- `web-scraping`

_Importance: 3 · Confidence: 1_
