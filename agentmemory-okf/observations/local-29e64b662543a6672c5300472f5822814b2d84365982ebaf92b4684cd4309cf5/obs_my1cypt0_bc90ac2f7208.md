---
type: CommandRun
title: Agent memory health and session listing check
description: Local agentmemory service on port 3111 verified via terminal
resource: agentmemory://observation/obs_my1cypt0_bc90ac2f7208
tags: ["agentmemory health check", "session pagination", "memory monitoring", "Bearer token auth", "curl API testing", "commandrun"]
timestamp: 2026-12-24T09:27:30.852235+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 5
confidence: 1
---
# Summary

The terminal command verified the agentmemory service health and retrieved 500 sessions with pagination. The service is healthy with approximately 1.8GB RSS and 103 seconds uptime. 411 of 500 sessions have summaries; the first three do not, and nextCursor indicates more sessions exist beyond the 500 limit.

## Facts
- Health endpoint: status healthy, rss 1802600448 bytes, heapUsed 760159656 bytes, heapLimit 4496293888 bytes, uptime 103s
- Sessions limit=500 returned count 500, nextCursor True, 411 with_summary, HTTP 200, 823215 bytes in 16.76s
- First 3 sessions have no summaries
- Command duration 17711ms, exit code 0, no error
- Authentication via Bearer token from AGENTMEMORY_SECRET in /home/davec/.agentmemory/.env
- Response body written to /tmp/s500.json

## Concepts
- agentmemory health check
- session pagination
- memory monitoring
- Bearer token auth
- curl API testing

## Files
- `/home/davec/.agentmemory/.env`
- `/tmp/s500.json`

_Importance: 5 · Confidence: 1_
