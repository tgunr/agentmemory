---
type: Search
title: Found _launch_configured_cwd function in server.py
description: Searched for pattern "def _launch_configured_cwd" in tui_gateway/server.py
resource: agentmemory://observation/obs_mtk31flx_7510a69bcf0d
tags: ["terminal.cwd resolution from config.yaml", "TUI gateway dashboard /chat launch profile", "TERMINAL_CWD environment variable", "search"]
timestamp: 2026-09-02T12:38:47.106717+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 4
confidence: 1
---
# Summary

Search located the _launch_configured_cwd function definition at line 2450 in server.py. The function resolves the working directory from config.yaml for dashboard /chat launch profiles because the in-memory TUI gateway process lacks the TERMINAL_CWD environment variable that the Node PTY child process receives, causing fresh chats to default to os.getcwd() otherwise.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- Function _launch_configured_cwd() defined at line 2450, returns str | None
- Resolves launch profile's terminal.cwd from config.yaml
- Dashboard /chat launch profile attaches to dashboard process's in-memory TUI gateway
- Node PTY child receives TERMINAL_CWD env var but in-memory process does not
- Reading process env alone leaves fresh chat starting in os.getcwd()

## Concepts
- terminal.cwd resolution from config.yaml
- TUI gateway dashboard /chat launch profile
- TERMINAL_CWD environment variable

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
