---
type: CommandRun
title: Ollama restart check after SIGKILL
description: Verified Ollama on port 11434 after hard kill; API returned no models.
resource: agentmemory://observation/obs_mwzg8n2m_e5a6fef34018
tags: ["Ollama runtime", "launchctl job termination", "localhost:11434 API check", "lsof port and connection inspection", "commandrun"]
timestamp: 2026-11-27T20:43:58.030362+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 5
confidence: 1
---
# Summary

A terminal check hard-killed the Ollama launchd job, waited four seconds, and probed the local API. The service responded on port 11434 but reported an empty models array, while lsof showed Ollama listening and a python client connected through local port 50222.

## Facts
- Ran a terminal command that sent SIGKILL to the launchd job gui/501/com.davec.ollama-lan, slept 4 seconds, queried http://localhost:11434/api/ps, and listed processes on port 11434 with lsof.
- The /api/ps response was a JSON object containing an empty models array.
- lsof showed ollama PID 35795 owned by davec listening on TCP *:11434 and having an established IPv6 connection from localhost:11434 to localhost:50222.
- A python3.1 process with PID 66067 owned by davec had an established IPv4 connection from localhost:50222 to localhost:11434.
- The command exited with code 0 and produced no error message.

## Concepts
- Ollama runtime
- launchctl job termination
- localhost:11434 API check
- lsof port and connection inspection

_Importance: 5 · Confidence: 1_
