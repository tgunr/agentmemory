---
type: CommandRun
title: himalaya message read rejected --no-headers flag
description: Terminal loop attempting to read 5 iCloud email messages
resource: agentmemory://observation/obs_my3sxsih_12de64b536d5
tags: ["himalaya", "email CLI client", "command line argument parsing", "commandrun"]
timestamp: 2026-12-26T02:30:13.913845+00:00
source: agentmemory
session_id: local-5e7a988530450fb04763acfd0e4f0a75396ea98cd6163a8d83ecc71f47fad983
importance: 4
confidence: 1
---
# Summary

A shell loop tried to read five iCloud email message IDs using himalaya message read with the --no-headers flag, but the flag is unsupported by this version of himalaya. Every invocation produced the same argument error, though the overall shell command exited successfully. The user was advised to use '-- --no-headers' to pass the flag as a value.

## Facts
- Tool: terminal; command attempted to read iCloud messages 370268, 370255, 370253, 370261, 370254
- himalaya binary at /opt/homebrew/bin/himalaya, account "default"
- All 5 invocations failed: error: unexpected argument '--no-headers' found
- himalaya suggests passing '--no-headers' as a value using '-- --no-headers'
- Shell exit code was 0 despite all himalaya calls erroring

## Concepts
- himalaya
- email CLI client
- command line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
