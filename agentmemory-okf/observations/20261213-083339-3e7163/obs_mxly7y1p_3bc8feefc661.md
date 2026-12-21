---
type: CommandRun
title: Analyzed session write refused logs in hermes gui.log
description: Ran grep/uniq against ~/.hermes/logs/gui.log for 2026-12-13 refusals
resource: agentmemory://observation/obs_mxly7y1p_3bc8feefc661
tags: ["log analysis", "session write refused", "gateway profile lock", "websocket client_disconnect", "commandrun"]
timestamp: 2026-12-13T14:38:14.557657+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 5
confidence: 1
---
# Summary

A terminal command was run to summarize today's session write refusals from the hermes GUI log. It found 9 refusals all between 08:00-08:59 on 2026-12-13, caused by the gateway runtime already owning the profile /Users/davec/.hermes, indicating an exclusive lock conflict rather than a network or HTTP error.

## Facts
- Log file: ~/.hermes/logs/gui.log
- 9 "session write refused" incidents occurred on 2026-12-13, all in hour 08
- First refusal: 2026-12-13 08:30:36,615; last two at 08:36:21,927 (duplicate timestamp)
- Refusal reason: Exclusive maintenance refused: Gateway runtime already owns profile /Users/davec/.hermes. Drain and stop the gateway, then retry.
- Other refusal-related lines showed websocket closures (client_disconnect code=1005) but no 409/503/unavailable errors
- Command exited with code 0, no error

## Concepts
- log analysis
- session write refused
- gateway profile lock
- websocket client_disconnect

## Files
- `~/.hermes/logs/gui.log`

_Importance: 5 · Confidence: 1_
