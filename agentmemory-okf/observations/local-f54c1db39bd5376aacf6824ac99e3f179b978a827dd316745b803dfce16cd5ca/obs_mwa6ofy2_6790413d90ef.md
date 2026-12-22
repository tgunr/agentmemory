---
type: CommandRun
title: Ollama API tags endpoint unreachable despite listener
description: Diagnostic check of ollama on port 11434, swap pressure, and app client PID 3306
resource: agentmemory://observation/obs_mwa6ofy2_6790413d90ef
tags: ["HTTP connection failure / curl timeout", "ollama service", "swap memory pressure", "process monitoring", "commandrun"]
timestamp: 2026-11-10T04:22:04.722078+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

Ollama is bound to port 11434 but the /api/tags endpoint is not responding (HTTP 000, 60s timeout), so the JSON model list could not be retrieved. Swap is heavily pressured at ~90% used, and the app client PID 3306 is idle. The terminal wrapper's exit code is unreliable because it reflects the final pipe stage.

## Facts
- ollama process PID 65049 is listening on *:11434
- curl to http://127.0.0.1:11434/api/tags returned HTTP 000 and timed out after 60s
- /tmp/final_tags.json was empty or invalid; python json.load raised a traceback
- Swap usage: total 11264.00M, used 10146.81M, free 1117.19M (encrypted)
- PID 3306 elapsed 01-07:44:50 with 0.0% CPU
- Run treated as FAILED: exit_code 0 came from head pipeline, not the curl command

## Concepts
- HTTP connection failure / curl timeout
- ollama service
- swap memory pressure
- process monitoring

## Files
- `/tmp/final_tags.json`

_Importance: 5 · Confidence: 1_
