---
type: discovery
title: Discovery of web-scraping skill documentation
description: Skill definition and workflow for authenticated scraping
resource: agentmemory://observation/obs_mxkvh13k_f94a15ca5403
tags: ["web scraping", "Cloudflare bypass", "Playwright", "authenticated scraping", "browser automation", "TLS fingerprinting", "discovery"]
timestamp: 2026-12-12T20:33:33.392230+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 6
confidence: 1
---
# Summary

The agent retrieved the definition for the 'web-scraping' skill. This documentation provides a critical decision matrix for handling Cloudflare protection, recommending a hybrid approach of using computer-use for authentication and Playwright for automated scraping and downloads.

## Facts
- The `web-scraping` skill is designed for scraping login-walled sites and downloading files behind authentication.
- `browser_exec` fails on Cloudflare-protected sites because curl/requests are blocked by TLS-fingerprint checks and JS evaluation times out on heavy pages.
- The recommended workflow is to use `computer_use` to login and establish Cloudflare clearance, then use Playwright with the existing Chrome user data directory for scraping and downloads.
- Playwright with a Chrome profile can bypass Cloudflare JS challenges by inheriting cookies/sessions.

## Concepts
- web scraping
- Cloudflare bypass
- Playwright
- authenticated scraping
- browser automation
- TLS fingerprinting

## Files
- `web-scraping`

_Importance: 6 · Confidence: 1_
