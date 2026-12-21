---
type: CommandRun
title: Local service port check confirms Ollama and Python listeners
description: Verified listening ports 11434 and 8765 on localhost
resource: agentmemory://observation/obs_mxvzswnq_fe846cdc1404
tags: ["port listening", "service health check", "Ollama", "lsof", "localhost", "commandrun"]
timestamp: 2026-12-20T15:20:13.910375+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command checked local service availability by querying Ollama's API endpoint and listing listening TCP ports. The curl portion produced no visible output, but lsof confirmed ollama is listening on all interfaces port 11434 and a Python process is listening on localhost port 8765. Both services required for the session are confirmed running.

## Facts
- Ollama process (PID 21431) is listening on TCP *:11434 (IPv6)
- python3.1 process (PID 41256) is listening on TCP 127.0.0.1:8765
- Command used curl with 5s timeout to Ollama /api/tags and lsof to list TCP listeners
- Exit code was 0 with no error

## Concepts
- port listening
- service health check
- Ollama
- lsof
- localhost

_Importance: 4 · Confidence: 1_
