---
type: CommandRun
title: Tail desktop.log showing compaction, model fallbacks, and shutdown
description: ~/.hermes/logs/desktop.log last 120 lines
resource: agentmemory://observation/obs_muo0lurw_db2d898156ac
tags: ["context compaction", "model fallback", "SSH tunnel", "desktop shutdown", "commandrun"]
timestamp: 2026-09-30T11:21:28.072721+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

The desktop.log tail captured a session that underwent repeated context compaction (6 times) with escalating accuracy warnings, exhausted its primary model (moa) and a free fallback (poolside/laguna-s-2.1) due to billing/quota and rate limits, then fell back to stepfun/step-3.7-flash:free. The session ended with SSH tunnel teardown and an unclean desktop shutdown reporting "Hermes Desktop is quitting."

## Facts
- Session was compressed 6 times; accuracy degradation warnings appeared each time
- Model fallback chain: default via moa unavailable (billing/quota) → poolside/laguna-s-2.1:free via kilocode (rate limit) → stepfun/step-3.7-flash:free via kilocode
- SSH forward 127.0.0.1:51701 cancelled and control master closed at 10:25:32.812Z
- Hermes Desktop quit with error "Hermes Desktop is quitting" in electron-main.mjs during shutdown
- Log path: /Users/davec/.hermes/logs/desktop.log

## Concepts
- context compaction
- model fallback
- SSH tunnel
- desktop shutdown

## Files
- `~/.hermes/logs/desktop.log`

_Importance: 4 · Confidence: 1_
