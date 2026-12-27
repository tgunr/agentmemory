---
type: CommandRun
title: Inspect default profile providers and system memory state
description: Diagnostic check of chat routing and RAM/swap usage
resource: agentmemory://observation/obs_mta44yui_a1ccf0f8849b
tags: ["provider configuration", "Ollama", "memory diagnostics", "swap usage", "commandrun"]
timestamp: 2026-08-26T13:11:49.724195+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

The default profile routes chat to agentmemory on :8081 and local llama.cpp/turboquant servers on :8080, not Ollama on :8000, and the Ollama process is effectively idle. System has 32 GB RAM with modest free/inactive pages and substantial historical pageouts but no active swap files.

## Facts
- Default profile provider is set to "agentmemory" (config line 89)
- Providers configured: agentmemory at http://127.0.0.1:8081/v1 (model llama3.2:3b), llama.cpp at http://127.0.0.1:8080/v1, turboquant at http://127.0.0.1:8080/v1 (model qwen3-14b-tq4)
- No :8000 endpoint referenced in profile; chat does not target Ollama's default port
- Ollama PID 98268 RSS 1744 KB, indicating idle process with no model loaded
- Hardware RAM 32.0 GB; vm_stat free=5257 inactive=23240 active=25319 spec=1386 pages (16KB each); pageouts=1,351,458
- No swap files present (0 files under /private/var/vm/swapfile*)

## Concepts
- provider configuration
- Ollama
- memory diagnostics
- swap usage

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
