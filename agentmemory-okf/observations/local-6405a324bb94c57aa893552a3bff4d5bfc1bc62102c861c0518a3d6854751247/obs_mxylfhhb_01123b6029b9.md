---
type: CommandRun
title: Failed to read emails 369927/369928 via himalaya CLI
description: Invalid --preview flag rejected by himalaya message read
resource: agentmemory://observation/obs_mxylfhhb_01123b6029b9
tags: ["himalaya CLI", "email reading", "command-line argument validation", "commandrun"]
timestamp: 2026-12-22T11:01:11.615450+00:00
source: agentmemory
session_id: local-6405a324bb94c57aa893552a3bff4d5bfc1bc62102c861c0518a3d6854751247
importance: 2
confidence: 1
---
# Summary

The agent attempted to preview two email messages through the himalaya CLI but passed an unsupported --preview flag. The CLI rejected the argument and printed the correct usage syntax, so no message content was retrieved.

## Facts
- Command looped over message IDs 369927 and 369928 using himalaya message read --account default --preview
- himalaya rejected --preview as an unexpected argument for the message read subcommand
- Correct usage is: himalaya message read --account <NAME> <ID>
- Both invocations failed identically; process exit code was 0 despite errors

## Concepts
- himalaya CLI
- email reading
- command-line argument validation

_Importance: 2 · Confidence: 1_
