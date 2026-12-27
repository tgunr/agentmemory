---
type: CommandRun
title: Hermes config and session DB inspection returned empty
description: Post-tool-call hook output for a terminal command checking /home/davec/.hermes
resource: agentmemory://observation/obs_mxyk0ejt_01e32bd60950
tags: ["Hermes config", "session database", "sqlite", "grep", "commandrun"]
timestamp: 2026-12-22T10:21:28.361218+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 3
confidence: 1
---
# Summary

A terminal command was run to inspect the Hermes configuration and session database state. It searched for "Subq" in config.yaml, listed session database files, and queried sqlite tables in state.db, but all three parts returned empty results, indicating no relevant configuration or session data exists at those paths.

## Facts
- Command: grep -a "Subq" /home/davec/.hermes/config.yaml | head -3; echo ---; ls /home/davec/.hermes/sessions/*.db 2>/dev/null | head; sqlite3 /home/davec/.hermes/sessions/state.db ".tables" 2>/dev/null | head
- Tool output was "---\n" with exit_code 0 and no error
- No matches for "Subq" in config.yaml, no session .db files listed, no sqlite tables returned
- Task ID: api-60cb742706742e28, tool_call_id: call_b11daa851deb000e1f09c784

## Concepts
- Hermes config
- session database
- sqlite
- grep

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/sessions/state.db`

_Importance: 3 · Confidence: 1_
