---
type: CommandRun
title: Verified DC shell and Hermes agent installation
description: Started process via mcp__desktop_commander__start_process
resource: agentmemory://observation/obs_mt7h76vj_4b2db7c3604c
tags: ["desktop commander shell", "Hermes Agent", "version check", "commandrun"]
timestamp: 2026-08-24T16:54:10.061523+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 3
confidence: 1
---
# Summary

Ran a shell command through desktop commander to verify the environment works and check the Hermes agent version. Output confirms shell access, user context, Hermes binary location, and version details including Python and OpenAI SDK versions.

## Facts
- Command executed in /bin/zsh with PID 93497
- Hostname: mini.local, user: davec
- Hermes located at /Users/davec/.local/bin/hermes
- Hermes Agent v0.20.5 (2026.8.19), upstream 057dcdf2, local b7fc799b (+3 carried commits)
- Install directory: /Users/davec/.hermes/hermes-agent, install method: git
- Python 3.11.15, OpenAI SDK 2.24.0

## Concepts
- desktop commander shell
- Hermes Agent
- version check

## Files
- `/Users/davec/.local/bin/hermes`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
