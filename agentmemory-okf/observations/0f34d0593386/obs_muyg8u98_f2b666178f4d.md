---
type: file_edit
title: Fix Ollama startup crash-loop
description: Redirect logs to local disk to avoid TCC permission errors
resource: agentmemory://observation/obs_muyg8u98_f2b666178f4d
tags: ["macOS TCC permissions", "launchd job failure", "shell redirection error", "Samba mount permissions", "ollama startup", "file_edit"]
timestamp: 2026-10-07T18:36:56.489392+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 6
confidence: 1
---
# Summary

Modified the Ollama startup script to bypass macOS TCC (Transparency, Consent, and Control) restrictions. By moving log redirection from a network-mounted Samba directory to a local directory, we prevent launchd job failures caused by permission errors during shell redirection.

## Facts
- Original log path ~/.ollama/logs was a symlink to a Samba mount (/Volumes/AI/ollama/.ollama/logs).
- launchd jobs fail with "Operation not permitted" (TCC) when attempting to write to the Samba mount via redirection.
- The shell crash-loops because the redirect fails before `ollama serve` even begins.
- Logs are now redirected to a new local directory: /Users/davec/.ollama/logs-local

## Concepts
- macOS TCC permissions
- launchd job failure
- shell redirection error
- Samba mount permissions
- ollama startup

## Files
- `/Users/davec/.ollama/start-ollama.sh`

_Importance: 6 · Confidence: 1_
