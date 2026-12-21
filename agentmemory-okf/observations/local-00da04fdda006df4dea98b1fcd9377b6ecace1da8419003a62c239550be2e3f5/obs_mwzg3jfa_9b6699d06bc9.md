---
type: CommandRun
title: Inspect processes connected to Ollama port 11434
description: lsof shows Ollama listening and two active clients
resource: agentmemory://observation/obs_mwzg3jfa_9b6699d06bc9
tags: ["Ollama server", "lsof port inspection", "TCP socket states (LISTEN/ESTABLISHED)", "localhost vs non-loopback binding", "commandrun"]
timestamp: 2026-11-27T20:40:00.022435+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 4
confidence: 1
---
# Summary

A diagnostic lsof call was used to determine which processes hold connections to the Ollama API port. Results show Ollama itself (PID 31995) is the listener and a single Python 3.1 process (PID 66067) holds two local connections to it, alongside one inbound connection from pve.local. This matters because the Ollama server is exposed beyond loopback (10.1.2.7:11434), which is relevant for network/security or connectivity debugging.

## Facts
- Ran: lsof -i :11434 2>/dev/null | head -20 (exit code 0, 175ms)
- ollama PID 31995 (user davec) is LISTENing on TCP *:11434 over IPv6
- Two ESTABLISHED connections to localhost:11434 from python3.1 PID 66067 (ports 49789 and 49798)
- One remote ESTABLISHED connection: 10.1.2.7:11434 -> pve.local:46780, meaning Ollama listens on a non-loopback interface

## Concepts
- Ollama server
- lsof port inspection
- TCP socket states (LISTEN/ESTABLISHED)
- localhost vs non-loopback binding

_Importance: 4 · Confidence: 1_
