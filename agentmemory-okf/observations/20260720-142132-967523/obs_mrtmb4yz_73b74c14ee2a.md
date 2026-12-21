---
type: Error
title: Browser console sessions check blocked by security guard
description: browser_console expression tried to read agentmemory_viewer_token from web storage and call /agentmemory/sessions; blocked as unsafe primitive use
resource: agentmemory://observation/obs_mrtmb4yz_73b74c14ee2a
tags: ["browser_console unsafe evaluate restriction", "web storage access", "agentmemory viewer sessions API", "Bearer authentication header", "browser.allow_unsafe_evaluate config flag", "error"]
timestamp: 2026-07-20T19:28:43.494134+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

An attempt to inspect the agentmemory viewer's sessions list via a browser_console expression was blocked by a safety guard because the expression used web storage to read an auth token and send it as a Bearer header. The failure did not reveal session data; it surfaced the safe alternatives for browser inspection and the opt-in flag for trusted pages.

## Facts
- browser_console expression attempted to retrieve token via web storage for key 'agentmemory_viewer_token' and logged presence with !!token
- The expression planned a fetch to REST + '/agentmemory/sessions' with headers Cache-Control: no-cache and Authorization: Bearer token, then logged status, presence of 'sessions' key, and sessions array length
- Expression also tried to log innerHTML head of #view-sessions element, falling back to 'NO EL'
- Tool returned success:false with error: blocked because the browser JavaScript primitive for web storage was deemed sensitive
- Error guidance advised using browser_snapshot, browser_get_images, or browser_console without expression for normal inspection
- Error guidance allowed setting browser.allow_unsafe_evaluate: true in config.yaml only for trusted pages when access is explicitly required

## Concepts
- browser_console unsafe evaluate restriction
- web storage access
- agentmemory viewer sessions API
- Bearer authentication header
- browser.allow_unsafe_evaluate config flag

## Files
- `config.yaml`

_Importance: 3 · Confidence: 1_
