---
type: CommandRun
title: Checked ports 63317 and 60999 for listening processes
description: Network port availability verification
resource: agentmemory://observation/obs_mt38isaq_ce017b51895b
tags: ["network port checking", "ss command", "lsof command", "commandrun"]
timestamp: 2026-08-21T17:40:09.789590+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

Executed shell commands to verify whether TCP ports 63317 and 60999 are in use. The `ss` and `lsof` commands produced no output, confirming neither port has a listening process. This indicates both ports are available for binding by a new service.

## Facts
- Ran `ss -tlnp` filtered for ports 63317 and 60999, plus `lsof -i TCP:63317`
- Both commands returned empty output with exit code 0
- No processes are listening on TCP ports 63317 or 60999

## Concepts
- network port checking
- ss command
- lsof command

_Importance: 2 · Confidence: 1_
