---
type: FileRead
title: Read claims.py lines 100-200 in reminders-kanban plugin
description: Inspecting claim parsing logic in /home/davec/.hermes/plugins/reminders-kanban
resource: agentmemory://observation/obs_mxu4alkb_656b26f69149
tags: ["reminder claims parsing", "task ownership and takeover", "URL-based claim links", "fileread"]
timestamp: 2026-12-19T07:50:25.451232+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

Viewed the middle section of claims.py to understand how reminder claims are parsed. The code handles both local "Only on this Mac" claim forms and remote link-based claims, extracting owner/link IDs, Mac names, takeover counts, and start timestamps.

## Facts
- File: /home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/claims.py
- Function _take(taken, count) returns 0 if no taken value, else int(count) if positive digit, else 1
- Function _host_name(host) derives a Mac name from hostname's first label; returns "" if numeric/IP
- Function _link_claim(url) parses a URL into owner, link, mac, taken, take, start via regex and query params
- Function claims(notes) iterates reminder notes lines, matching local/old claim forms and link lines
- Local claims store mac, owner, link, start, taken ("from"), take; link claims come from URLs

## Concepts
- reminder claims parsing
- task ownership and takeover
- URL-based claim links

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/claims.py`

_Importance: 4 · Confidence: 1_
