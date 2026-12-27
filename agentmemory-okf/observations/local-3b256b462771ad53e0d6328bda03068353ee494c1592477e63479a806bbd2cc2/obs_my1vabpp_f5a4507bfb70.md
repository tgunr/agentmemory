---
type: CommandRun
title: Himalaya message read failed: --preview flag unsupported
description: Attempted to preview two emails via himalaya CLI with invalid --preview option
resource: agentmemory://observation/obs_my1vabpp_f5a4507bfb70
tags: ["himalaya CLI", "email client", "CLI flag error", "message read", "commandrun"]
timestamp: 2026-12-24T18:00:25.549976+00:00
source: agentmemory
session_id: local-3b256b462771ad53e0d6328bda03068353ee494c1592477e63479a806bbd2cc2
importance: 2
confidence: 1
---
# Summary

The agent tried to read two email messages (IDs 370174 and 370173) with the himalaya CLI using an unsupported --preview flag, so neither message content was retrieved. Future attempts must use the valid syntax himalaya message read --account <NAME> <ID> without --preview to fetch message bodies.

## Facts
- Command ran: himalaya message read 370174 --account default --preview and himalaya message read 370173 --account default --preview
- Both commands errored with 'unexpected argument --preview found' and usage: himalaya message read --account <NAME> <ID>
- The CLI does not support a --preview flag for message read; preview must be done another way
- Pipeline exit code was 0 because head exited successfully despite the errors

## Concepts
- himalaya CLI
- email client
- CLI flag error
- message read

_Importance: 2 · Confidence: 1_
