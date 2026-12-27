---
type: Error
title: Himalaya --preview flag unsupported for message read
description: Attempted to read Gmail messages 114751 and 114775
resource: agentmemory://observation/obs_mxvqj0on_d91b5b470795
tags: ["himalaya CLI", "email client", "command-line arguments", "error"]
timestamp: 2026-12-20T11:00:36.021763+00:00
source: agentmemory
session_id: local-775f53d10e81d350397dd8eca902d6a5e612045a11e7d5d8235578b1faca3020
importance: 3
confidence: 1
---
# Summary

A shell loop tried to read two Gmail messages (114751 and 114775) using the himalaya CLI with an unsupported --preview flag. Both calls returned the same argument error, showing that himalaya message read accepts only --account and a message ID, with no preview option. The terminal command itself exited 0 because the error output was captured and piped.

## Facts
- Command used /opt/homebrew/bin/himalaya message read --account gmail <ID> --preview for message IDs 114751 and 114775
- Both invocations failed with: error: unexpected argument '--preview' found
- himalaya message read usage is: himalaya message read --account <NAME> <ID>
- The --preview argument is not supported by the himalaya message read subcommand
- Shell wrapper captured stderr via 2>&1 and piped through head -30

## Concepts
- himalaya CLI
- email client
- command-line arguments

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
