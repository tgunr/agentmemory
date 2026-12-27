---
type: CommandRun
title: Chrome DevTools Protocol version and target discovery
description: Queried local CDP endpoint on port 9333 to inspect browser targets
resource: agentmemory://observation/obs_mtd8vdh4_ea084f130e95
tags: ["Chrome DevTools Protocol", "CDP", "browser debugging", "local port inspection", "commandrun"]
timestamp: 2026-08-28T17:47:38.869610+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A terminal command polled the local Chrome DevTools Protocol endpoint at 127.0.0.1:9333 to retrieve version info and enumerate active browser targets. The response confirmed Chrome 144 with CDP 1.3 and revealed a single open page target. The operation triggered a security warning for piping remote output directly into python3 but was auto-approved.

## Facts
- Command: sleep 5; curl http://127.0.0.1:9333/json/version; curl http://127.0.0.1:9333/json piped to python3 to list page targets
- Browser: Chrome/144.0.7559.236, Protocol-Version: 1.3
- One page target found with ID 0B16CFA5159F
- Security scan flagged command as HIGH (pipe curl to python3 interpreter), auto-approved by smart approval

## Concepts
- Chrome DevTools Protocol
- CDP
- browser debugging
- local port inspection

## Files
- `http://127.0.0.1:9333/json/version`
- `http://127.0.0.1:9333/json`

_Importance: 5 · Confidence: 1_
