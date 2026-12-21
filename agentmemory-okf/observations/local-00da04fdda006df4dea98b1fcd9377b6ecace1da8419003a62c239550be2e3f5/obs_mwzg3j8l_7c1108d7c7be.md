---
type: CommandRun
title: Check whether ~/.ollama is on Samba and inspect ollama logs
description: Diagnosing who is requesting DeepSeek from local Ollama
resource: agentmemory://observation/obs_mwzg3j8l_7c1108d7c7be
tags: ["Ollama local model storage", "Samba mount inspection", "macOS unified log (log show predicate)", "DeepSeek request tracing", "local model run", "commandrun"]
timestamp: 2026-11-27T20:39:59.781193+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 3
confidence: 1
---
# Summary

The agent verified that the Ollama data directory is local rather than hosted on a Samba share, and that no recent Ollama log lines mention DeepSeek loading or request activity. This rules out a network-mounted model store and suggests the suspected DeepSeek activity is either not recent or not captured by the macOS unified log predicate.

## Facts
- Command: mount | grep ollama; ls -la ~/.ollama; log show --predicate 'process == "ollama"' --last 2m | grep -i "deepseek\|loading\|request"
- mount | grep ollama returned no matches, so ~/.ollama is not a Samba mount
- ~/.ollama exists locally, owned by user davec (staff), modified Nov 27 14:17, 17 entries (~96 KB), contains a backup directory and .DS_Store
- log show predicate produced no matching lines for deepseek/loading/request in the last 2 minutes
- Exit code 0, no error; duration 4354 ms

## Concepts
- Ollama local model storage
- Samba mount inspection
- macOS unified log (log show predicate)
- DeepSeek request tracing
- local model run

## Files
- `~/.ollama`
- `~/.ollama/backup`

_Importance: 3 · Confidence: 1_
