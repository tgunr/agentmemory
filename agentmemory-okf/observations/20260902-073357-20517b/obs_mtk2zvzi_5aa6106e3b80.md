---
type: CommandRun
title: Inspected TUI process working directories via ps eww
description: Checked environment variables for processes 6513 and 6475 to determine terminal cwd
resource: agentmemory://observation/obs_mtk2zvzi_5aa6106e3b80
tags: ["process environment inspection", "current working directory", "TERMINAL_CWD", "PID", "terminal gateway", "commandrun"]
timestamp: 2026-09-02T12:37:35.018771+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 2
confidence: 1
---
# Summary

A diagnostic shell command inspected the environment of two running TUI processes by PID. It showed different working-directory-related values for the gateway and launcher, which can matter for relative path resolution and terminal session context.

## Facts
- Process 6513 (TUI gateway) had PWD=/Users/davec/.hermes/hermes-agent, HOME=/Users/davec, and TERMINAL_CWD=/Users/davec.
- Process 6475 (TUI launcher) had PWD=/Users/davec/.hermes/hermes-agent; no TERMINAL_CWD was shown in its environment output.
- The command exited with code 0 and no error.

## Concepts
- process environment inspection
- current working directory
- TERMINAL_CWD
- PID
- terminal gateway

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_
