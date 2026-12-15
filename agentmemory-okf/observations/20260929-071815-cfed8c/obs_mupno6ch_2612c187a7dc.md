---
type: discovery
title: Skill Discovery: web-scraping
description: Details on authenticated web scraping and file download workflows
resource: agentmemory://observation/obs_mupno6ch_2612c187a7dc
tags: ["authenticated web scraping", "Cloudflare bot protection", "Playwright browser automation", "Chrome user data directory", "TLS fingerprinting", "discovery"]
timestamp: 2026-10-01T14:54:53.728195+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 5
confidence: 1
---
# Summary

The user queried the available 'web-scraping' skill. The skill documentation provides a highly detailed decision matrix and workflow for bypassing Cloudflare and handling authenticated downloads using Playwright and existing Chrome profiles.

## Facts
- The `web-scraping` skill is designed for scraping login-walled sites and downloading files behind authentication.
- `browser_exec` fails on Cloudflare-protected sites due to TLS-fingerprint checks and JS evaluation timeouts on heavy pages (1000+ elements).
- The recommended workflow for Cloudflare-protected sites is: use `computer_use` for manual login to establish a Chrome profile clearance, then use Playwright with the existing Chrome user data directory for scraping and downloads.
- `curl`/`wget`/`requests` are unreliable for sites with Cloudflare protection (returns 403).

## Concepts
- authenticated web scraping
- Cloudflare bot protection
- Playwright browser automation
- Chrome user data directory
- TLS fingerprinting

## Files
- `web-scraping`

_Importance: 5 · Confidence: 1_
