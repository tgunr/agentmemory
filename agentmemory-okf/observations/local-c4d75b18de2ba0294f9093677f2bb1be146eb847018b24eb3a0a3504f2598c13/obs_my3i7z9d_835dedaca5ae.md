---
type: CommandRun
title: himalaya message read fails with unsupported --preview flag
description: Shell loop reading iCloud messages via himalaya CLI
resource: agentmemory://observation/obs_my3i7z9d_835dedaca5ae
tags: ["himalaya CLI", "command-line argument error", "commandrun"]
timestamp: 2026-12-25T21:30:13.441502+00:00
source: agentmemory
session_id: local-c4d75b18de2ba0294f9093677f2bb1be146eb847018b24eb3a0a3504f2598c13
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to preview six iCloud email messages using the himalaya CLI binary at /opt/homebrew/bin/himalaya, passing --preview and --no-headers to message read. All six invocations returned the same argument error because the installed himalaya version does not accept --preview for message read. The overall command exited with code 0 despite the per-message failures.

## Facts
- Attempted to read 6 iCloud messages (IDs: 370255, 370254, 370261, 370259, 370251, 370239) using /opt/homebrew/bin/himalaya
- All 6 invocations failed with error: unexpected argument '--preview' found
- himalaya message read usage is: himalaya message read --account <NAME> <ID>, with no --preview flag supported
- Command ran in /tmp with exit code 0 despite errors due to pipeline structure

## Concepts
- himalaya CLI
- command-line argument error

## Files
- `/opt/homebrew/bin/himalaya`
- `/tmp`

_Importance: 3 · Confidence: 1_
