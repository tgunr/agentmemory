---
type: CommandRun
title: pbs command not found when dumping pboard
description: Attempted to inspect pasteboard services via pbs CLI
resource: agentmemory://observation/obs_mwzak43m_d2a086bcfa47
tags: ["pasteboard", "macOS system services", "missing CLI tool", "commandrun"]
timestamp: 2026-11-27T18:04:55.618290+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to dump the pboard (pasteboard) services using the `pbs` CLI, but the binary was not found on the system PATH. No pasteboard data was retrieved; an alternative method or full path to pbs is needed.

## Facts
- Command `pbs -dump_pboard` failed with "command not found"
- Exit code 0 reported despite failure; shell printed error to stderr
- pbs binary is not on PATH in /opt/homebrew/bin/bash environment

## Concepts
- pasteboard
- macOS system services
- missing CLI tool

_Importance: 3 · Confidence: 1_
