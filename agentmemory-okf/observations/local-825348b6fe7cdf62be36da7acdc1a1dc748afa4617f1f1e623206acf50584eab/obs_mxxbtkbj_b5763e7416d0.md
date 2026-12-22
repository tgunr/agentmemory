---
type: CommandRun
title: Freefall.app launch and health check diagnostics
description: Terminal command to start Freefall.app, verify process/socket, inspect logs and runs directory
resource: agentmemory://observation/obs_mxxbtkbj_b5763e7416d0
tags: ["Freefall.app macOS application launch", "Unix domain socket connection refusal", "Gemini Live API provider error", "AI Studio prepayment credits depleted", "commandrun"]
timestamp: 2026-12-21T13:44:26.143845+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Freefall.app was launched and the process started, but the control socket connection was refused and brain.log shows Gemini Live API errors due to depleted prepayment credits. The runs directory has one session file. Despite exit_code 0, the run should be treated as failed because the service did not become reachable via its control socket.

## Facts
- Freefall.app launched successfully as PID 43394 at /Applications/Freefall.app/Contents/MacOS/Freefall
- Control socket at ~/.freefall/control-8765.sock refused connection (ConnectionRefusedError, errno 61)
- brain.log contains repeated Gemini Live ProviderError: WebSocket closed code=1011, reason: prepayment credits depleted, directing to https://aistudio.google.
- Runs directory ~/Library/Application Support/Freefall/runs/ contains one session file: s_1741ef7d8bc64636930dfc4994b2b50c.jsonl
- Command duration was 11176ms with exit_code 0, though the pipeline contains failure indicators
- No TCP sockets were found listening on port 8765

## Concepts
- Freefall.app macOS application launch
- Unix domain socket connection refusal
- Gemini Live API provider error
- AI Studio prepayment credits depleted

## Files
- `/Applications/Freefall.app`
- `~/.freefall/control-8765.sock`
- `~/Library/Logs/Freefall/brain.log`
- `~/Library/Application Support/Freefall/runs/s_1741ef7d8bc64636930dfc4994b2b50c.jsonl`

_Importance: 5 · Confidence: 1_
