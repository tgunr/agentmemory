---
type: CommandRun
title: Inspected allpage/search endpoints in DPoPcDB6.js
description: Terminal command read a minified JS bundle and printed context around the allpage/search marker.
resource: agentmemory://observation/obs_mxkw9va0_027a3efc48a0
tags: ["JavaScript bundle inspection", "API endpoint discovery", "community search API", "HTTP POST JSON", "minified source mapping", "commandrun"]
timestamp: 2026-12-12T20:55:58.872589+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

A terminal inspection searched a minified JavaScript bundle for allpage/search-related API routes. It confirmed separate public and studio allpage search endpoints and neighboring community search endpoints, which is useful for locating the client-side search implementation.

## Facts
- Command ran in /tmp/atomm and used a Python heredoc to open DPoPcDB6.js, find the first occurrence of allpage/search, and print 2000 characters before it plus 300 characters after.
- The extracted bundle defines PP=kP('/community/v2/web/allpage/search') and FP=kP('/community/v1/studio/allpage/search') for allpage search endpoints.
- The kP helper calls B with method POST and JSON request/response types; other community search routes in the same output include /community/v3/web/search, /community/v1/web/tags/search, /community/v4/web/search, /community/v1/web/search/related, /community/v1/studio/web/search, /community/v2/web/search/count, and /community/v2/web/search_feedback.
- The command exited with code 0 and no error message.

## Concepts
- JavaScript bundle inspection
- API endpoint discovery
- community search API
- HTTP POST JSON
- minified source mapping

## Files
- `/tmp/atomm/DPoPcDB6.js`

_Importance: 4 · Confidence: 1_
