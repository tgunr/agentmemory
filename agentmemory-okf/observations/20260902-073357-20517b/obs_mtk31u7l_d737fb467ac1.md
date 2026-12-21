---
type: Search
title: TERMINAL_CWD usage found in tui_gateway/server.py
description: Searched *.py for TERMINAL_CWD; 93 total matches, results truncated
resource: agentmemory://observation/obs_mtk31u7l_d737fb467ac1
tags: ["TERMINAL_CWD environment variable", "terminal.cwd config resolution", "launch profile vs non-launch profile cwd", "issue #40334", "search"]
timestamp: 2026-09-02T12:39:06.029914+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

Searched for TERMINAL_CWD references in the tui_gateway Python codebase and found 93 matches, primarily in server.py. The code distinguishes between launch profile and non-launch profile working directory resolution, reading terminal.cwd from config.yaml directly rather than relying on the TERMINAL_CWD environment variable, which only applies to the launch profile. This addresses issue #40334 where sessions bound to other profiles were using stale env vars.

## Facts
- Search path: /Users/davec/.hermes/hermes-agent/tui_gateway
- Pattern: TERMINAL_CWD, file_glob: *.py, limit: 40, context: 5
- Total matches: 93, output truncated
- File with matches: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- Function _profile_configured_cwd at line 2420 resolves non-launch profile's terminal.cwd from its config.yaml (issue #40334)
- Function _launch_configured_cwd at line 2450 resolves launch profile's terminal.cwd from config.yaml directly
- Line 2475: return _launch_configured_cwd() or os.getenv("TERMINAL_CWD") or os.getcwd()
- Lines 3461-3465: session cwd falls back from profile config to launch profile's env var
- Desktop app-global remote mode serves every profile from one backend; TERMINAL_CWD env var belongs to launch profile only

## Concepts
- TERMINAL_CWD environment variable
- terminal.cwd config resolution
- launch profile vs non-launch profile cwd
- issue #40334

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
