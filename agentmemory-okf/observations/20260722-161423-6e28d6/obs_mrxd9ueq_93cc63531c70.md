---
type: Search
title: Search route/router patterns across /Users/davec
description: Content-mode search for route and router.py matches with limit 30
resource: agentmemory://observation/obs_mrxd9ueq_93cc63531c70
tags: ["route definitions", "router.py", "OSRM routing", "login rate limiting", "koa-router", "tokenizer vocabulary", "search"]
timestamp: 2026-07-23T10:26:51.306728+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 2
confidence: 1
---
# Summary

A broad filesystem search was run to locate route and router.py definitions or references across the home directory. The most useful findings are an OSRM routing base URL in a maps skill script and a code-review note about missing login rate limiting in a routes file. Other matches were model cache data, tokenizer vocabulary entries, and log noise, including a log credential that must remain redacted.

## Facts
- search_files scanned /Users/davec for route and router.py patterns and reported total_count 30; displayed results were truncated.
- /Users/davec/jo/skills/productivity/maps/scripts/maps_client.py line 44 defines OSRM_BASE as https://router.project-osrm.org/route/v1.
- /Users/davec/jo/skills/github/github-code-review/SKILL.md line 113 cites src/api/routes.py:112 and notes no rate limiting on the login endpoint.
- /Users/davec/Library/Logs/openwarp.log.old.4 contains log entries for saving AI provider edits for Kilo Gateway and includes an API key value; the secret was not reproduced.
- /Users/davec/Library/Logs/bluebubbles-server/main.log includes stack traces pointing to /Applications/BlueBubbles.app/Contents/Resources/app.asar/node_modules/koa-router/lib/router.js:423:16.

## Concepts
- route definitions
- router.py
- OSRM routing
- login rate limiting
- koa-router
- tokenizer vocabulary

## Files
- `/Users/davec/jo/skills/productivity/maps/scripts/maps_client.py`
- `/Users/davec/jo/skills/github/github-code-review/SKILL.md`
- `/Users/davec/models_dev_cache.json`
- `/Users/davec/Library/Logs/openwarp.log.old.4`
- `/Users/davec/Library/Logs/bluebubbles-server/main.log`

_Importance: 2 · Confidence: 1_
