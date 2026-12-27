---
type: CommandRun
title: CDP target list attempt failed - connection refused on port 9333
description: Checked Chrome DevTools Protocol endpoint for available browser targets
resource: agentmemory://observation/obs_mtyeoqm0_ac311e277009
tags: ["Chrome DevTools Protocol", "CDP remote debugging", "browser automation", "commandrun"]
timestamp: 2026-09-12T13:13:36.685871+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Attempted to enumerate Chrome DevTools Protocol targets on localhost port 9333, but the connection was refused, indicating no browser with remote debugging enabled is currently running on that port. This prevents CDP-based browser automation until a browser is launched with --remote-debugging-port=9333.

## Facts
- Attempted GET request to http://127.0.0.1:9333/json to list CDP targets
- Request failed with urlopen error Errno 61 Connection refused
- No CDP server is running/listening on port 9333

## Concepts
- Chrome DevTools Protocol
- CDP remote debugging
- browser automation

_Importance: 3 · Confidence: 1_
