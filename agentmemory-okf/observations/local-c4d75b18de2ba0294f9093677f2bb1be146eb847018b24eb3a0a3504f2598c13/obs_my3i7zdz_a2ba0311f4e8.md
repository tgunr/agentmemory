---
type: CommandRun
title: Himalaya email read fails due to unsupported --preview flag
description: Terminal command attempted to read 4 Gmail messages via himalaya CLI
resource: agentmemory://observation/obs_my3i7zdz_a2ba0311f4e8
tags: ["himalaya CLI", "command-line arguments", "shell scripting", "commandrun"]
timestamp: 2026-12-25T21:30:13.607860+00:00
source: agentmemory
session_id: local-c4d75b18de2ba0294f9093677f2bb1be146eb847018b24eb3a0a3504f2598c13
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to read four Gmail messages via the himalaya CLI, passing --preview to each invocation. The flag is not recognized by himalaya message read, causing all four reads to fail with argument errors. The wrapper tool reported success even though the underlying command produced errors for every message ID.

## Facts
- Command loop tried to read Gmail messages 115053, 115044, 115050, 115061 using /opt/homebrew/bin/himalaya
- All 4 reads failed with: error: unexpected argument '--preview' found
- himalaya message read usage is: himalaya message read --account <NAME> <ID>, with no --preview flag
- Wrapper tool reported exit_code 0 and is_error false despite underlying command errors

## Concepts
- himalaya CLI
- command-line arguments
- shell scripting

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
