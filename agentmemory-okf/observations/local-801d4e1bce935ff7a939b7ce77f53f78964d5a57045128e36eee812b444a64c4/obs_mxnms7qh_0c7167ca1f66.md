---
type: CommandRun
title: Terminal command failure: himalaya envelope list
description: Attempting to list envelopes with date filtering
resource: agentmemory://observation/obs_mxnms7qh_0c7167ca1f66
tags: ["CLI argument error", "himalaya CLI", "command syntax", "commandrun"]
timestamp: 2026-12-14T18:53:37.193045+00:00
source: agentmemory
session_id: local-801d4e1bce935ff7a939b7ce77f53f78964d5a57045128e36eee812b444a64c4
importance: 3
confidence: 1
---
# Summary

The attempt to filter himalaya envelopes by date using the 'after' argument failed because the CLI does not recognize it. The command syntax for date filtering is incorrect according to the tool's usage output.

## Facts
- Command executed: himalaya envelope list --account default --page-size 30 after 2026-12-12
- Error: unexpected argument 'after' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI
- command syntax

_Importance: 3 · Confidence: 1_
