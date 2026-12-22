---
type: CommandRun
title: /api/tags fails during active longgen generation
description: Terminal test on port 11502 with 200s timeout
resource: agentmemory://observation/obs_mwa6jvjx_cc5ad474a09d
tags: ["API endpoint availability under load", "connection timeout HTTP 000", "shell exit code masking with || fallback", "commandrun"]
timestamp: 2026-11-10T04:18:31.674035+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 6
confidence: 1
---
# Summary

While a longgen generation was active, a request to http://127.0.0.1:11502/api/tags could not establish a connection (HTTP 000) and timed out at the 90s curl limit. The generation process remained running throughout. The shell command's exit code 0 is misleading because it comes from a || fallback echo, so the run must be re-run bare to get the true exit code.

## Facts
- Command: sleep 5; check longgen process; curl -m 90 http://127.0.0.1:11502/api/tags; parse JSON; check longgen again
- gen running? yes before the curl request
- curl returned HTTP 000 (connection failure), no response body
- Request hit the 90s curl cap; real time 1m30.094s
- Python json.load failed because /tmp/p3.json contained no valid JSON
- gen still active? yes after the failed request
- exit_code 0 is from the shell || fallback, not the actual command; run must be treated as FAILED

## Concepts
- API endpoint availability under load
- connection timeout HTTP 000
- shell exit code masking with || fallback

## Files
- `/tmp/p3.json`

_Importance: 6 · Confidence: 1_
