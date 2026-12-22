---
type: CommandRun
title: fs_usage trace of Ollama filesystem activity
description: Ran curl to Ollama /api/tags while tracing filesystem ops matching "ollama."
resource: agentmemory://observation/obs_mwa6318e_e2f7b3ea9ed7
tags: ["fs_usage", "Ollama", "filesystem syscall tracing", "API health check", "commandrun"]
timestamp: 2026-11-10T04:05:25.883772+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 4
confidence: 1
---
# Summary

Monitored Ollama's filesystem behavior during an API tags request using fs_usage on macOS. The trace showed 374 file system events dominated by kevent and stat-family syscalls, with no operation latency above 0.05 seconds, indicating normal lightweight file access during the API call.

## Facts
- Command ran on 2026-11-10T04:05:25.883772+00:00
- fs_usage captured 374 filesystem events matching "ollama." into /tmp/fsu2.txt
- Background curl to http://127.0.0.1:11434/api/tags saved to /tmp/tags8.json
- No file operations exceeded the 0.05s latency threshold (empty top latencies section)
- Top op counts: kevent 94, stat64 63, lstat64 43, fstat64 38, fcntl 38, close 36, open 19, fstatfs64 19, getdirentries64 18

## Concepts
- fs_usage
- Ollama
- filesystem syscall tracing
- API health check

## Files
- `/tmp/fsu2.txt`
- `/tmp/tags8.json`

_Importance: 4 · Confidence: 1_
