---
type: discovery
title: Discovered Hermes API endpoint and listening ports
description: Searched Hermes source/config and probed local TCP listeners to map the API and websocket ports
resource: agentmemory://observation/obs_mtlokje8_58751fce35e5
tags: ["Hermes agent API", "localhost port discovery", "lsof TCP listeners", "FastAPI/uvicorn (not found in grep)", "discovery"]
timestamp: 2026-09-03T15:29:16.590298+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

The agent looked for the Hermes HTTP API endpoint and desktop backend websocket port, but the source grep produced no useful results. It then checked listening TCP ports and the Hermes config, locating the API at localhost:8001/v1 and several local Python listeners. This mapping helps identify which local services to use for integration.

## Facts
- ~/.hermes/config.yaml line 71 defines api: http://localhost:8001/v1
- Other config entries: AGENTMEMORY_URL=http://localhost:3111 (line 922) and OLLAMA_HOST=http://localhost:11434 (line 1069)
- lsof showed six python3.1 listeners: 127.0.0.1:54328 (pid 6016), 127.0.0.1:54329 (pid 7158), 127.0.0.1:54424 (pid 9657), 127.0.0.1:5001 (pid 17610), *:8787 (pid 17618), and 127.0.0.1:54530 (pid 80118)
- Grep for uvicorn/FastAPI/aiohttp/listen/port in tui_gateway/*.py returned no endpoint info, only unrelated lines from _stdin_recovery.py

## Concepts
- Hermes agent API
- localhost port discovery
- lsof TCP listeners
- FastAPI/uvicorn (not found in grep)

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
