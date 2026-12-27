---
type: CommandRun
title: Check Ollama port 11434 connections
description: Verify local Ollama LLM service is running and accepting connections
resource: agentmemory://observation/obs_mxudxdof_22978dac1f2e
tags: ["network socket inspection", "Ollama LLM service", "TCP established connections", "localhost port 11434", "commandrun"]
timestamp: 2026-12-19T12:20:04.863286+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect active TCP connections on port 11434 using the ss utility. The output confirms the Ollama LLM service (pid 437058) is running on 127.0.0.1:11434 with numerous established connections, including inbound connections from a node-MainThread process (pid 3266131), indicating the local model inference service is active and being consumed by client applications.

## Facts
- Command used ss -tnp to inspect TCP connections on port 11434
- Ollama process (pid=437058) is listening on 127.0.0.1:11434
- Multiple established connections exist between Ollama and localhost clients
- node-MainThread process (pid=3266131) has established connections to Ollama
- Command completed successfully with status ok in 508ms

## Concepts
- network socket inspection
- Ollama LLM service
- TCP established connections
- localhost port 11434

_Importance: 4 · Confidence: 1_
