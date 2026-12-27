---
type: CommandRun
title: Himalaya message read fails with --no-headers flag
description: Attempted to read messages 370268, 370255, 370254, 370261
resource: agentmemory://observation/obs_my3zdz1c_77089a668ac1
tags: ["himalaya CLI", "command-line argument error", "commandrun"]
timestamp: 2026-12-26T05:30:46.560182+00:00
source: agentmemory
session_id: local-d1f7a61885c2ec4443dcf059058c363690e801862ae20f3a988feee95cb7bb28
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to read four email messages using the himalaya CLI with the --no-headers flag, but that flag is unsupported by himalaya message read. All four attempts returned identical argument errors, though the overall command exited with code 0. The CLI flag needs to be removed or replaced before message content can be retrieved.

## Facts
- Command loop ran /opt/homebrew/bin/himalaya message read for IDs 370268, 370255, 370254, 370261 with --account default --no-headers
- All four attempts failed with: error: unexpected argument '--no-headers' found
- Usage shown: himalaya message read --account <NAME> <ID>
- Command exit code was 0 despite per-message errors; duration 338ms
- Working directory was /private/tmp

## Concepts
- himalaya CLI
- command-line argument error

_Importance: 3 · Confidence: 1_
