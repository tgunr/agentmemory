---
type: CommandRun
title: Hermes session renamed to document TurboQuant hang fix
description: Terminal command via post_tool_call hook
resource: agentmemory://observation/obs_mtg1knkf_612009c2fda8
tags: ["hermes sessions", "session management", "CLI tooling", "TurboQuant 14B", "commandrun"]
timestamp: 2026-08-30T16:46:39.949205+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 3
confidence: 1
---
# Summary

A Hermes CLI session was renamed to document a fix for a TurboQuant 14B /tq14 hang involving a port change from 8080 to 8000 and restarting a wedged server. The rename succeeded, but the follow-up verification using grep on hermes sessions list found no matches, indicated as non-error behavior.

## Facts
- Session ID 20260826_074003_574fea renamed successfully
- New session name: Fix TurboQuant 14B /tq14 hang: config port 8080→8000 + restart wedged server
- Verification grep on hermes sessions list returned no matches (exit code 1, described as not an error)
- Command executed under post_tool_call hook at 2026-08-30T16:46:39.949205+00:00

## Concepts
- hermes sessions
- session management
- CLI tooling
- TurboQuant 14B

_Importance: 3 · Confidence: 1_
