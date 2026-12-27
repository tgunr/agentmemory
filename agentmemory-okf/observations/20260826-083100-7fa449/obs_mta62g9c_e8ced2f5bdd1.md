---
type: CommandRun
title: Checked local listeners on ports 8000/8080, free RAM, and Hermes config endpoints
description: Environment diagnostic before routing requests to a local model server
resource: agentmemory://observation/obs_mta62g9c_e8ced2f5bdd1
tags: ["local LLM server port listening check", "Hermes provider config base_url", "macOS vm_stat memory calculation", "lsof TCP LISTEN socket inspection", "commandrun"]
timestamp: 2026-08-26T14:05:51.693731+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

A diagnostic check confirmed that only the local server on port 8000 is active, so the Hermes provider using base_url http://127.0.0.1:8000/v1 is the live local endpoint while port 8080 is free. Available RAM is 5.8 GiB, which bounds how large a local model can be loaded. This matters for choosing whether to route through the running local server or an unused/remote provider.

## Facts
- 127.0.0.1:8000 is listening, owned by python3.1 PID 18749, user davec, FD 5 IPv4 LISTEN
- Nothing is listening on TCP 8080
- Free RAM measured at 5.8 GiB using macOS vm_stat pages free + inactive multiplied by pagesize
- ~/.hermes/config.yaml line 5 sets base_url to http://127.0.0.1:8000/v1, and line 108 also points to http://127.0.0.1:8000/v1
- Other Hermes endpoints in config: http://127.0.0.1:11434/v1 (line 8), http://localhost:8001/v1 (line 69), http://127.0.0.1:8081/v1 (line 77), and https://api.kilo.ai/api/gateway (line 95)
- Config also shows context_length 128000 (line 282), bit_rate 128000 (line 435), and transport auto (line 748)

## Concepts
- local LLM server port listening check
- Hermes provider config base_url
- macOS vm_stat memory calculation
- lsof TCP LISTEN socket inspection

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
