---
type: CommandRun
title: Smart Search dashboard blocked by human verification
description: Browser automation attempted to load TylerTech portal dashboard
resource: agentmemory://observation/obs_mudwppbw_bae1fc37b3dd
tags: ["bot detection / human verification", "browser automation", "form field inspection", "commandrun"]
timestamp: 2026-09-23T09:34:47.418254+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Browser automation navigated to the TylerTech Smart Search dashboard but was blocked by a human verification security page. Only a single empty SELECT element was found on the security page, meaning the actual dashboard form fields could not be inspected. The bot detection prevented further automated access to the target application.

## Facts
- Target URL: https://portal-txpotter.tylertech.cloud/Portal/Home/Dashboard/29
- Page returned a Cloudflare-style human security check instead of the dashboard
- Security page displayed language options: Arabic, Czech, Danish, German, English, Spanish, French, Indonesian, Italian, Japanese, Korean, Dutch, Polish, Portuguese, Swedish, Thai, Turkish, Chinese
- Only one form field detected: a SELECT element with no id, type select-one, and no name
- Actual Smart Search dashboard content and form fields were not accessible
- Browser workspace: /Users/davec/.hermes/cache/browser-use/workspace/20260923_025849_597fdf

## Concepts
- bot detection / human verification
- browser automation
- form field inspection

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20260923_025849_597fdf`

_Importance: 5 · Confidence: 1_
