---
type: Error
title: Himalaya CLI rejects --no-headers flag
description: Attempted to read 4 email message IDs without headers
resource: agentmemory://observation/obs_my0l7j7i_4068e7ce59a5
tags: ["himalaya CLI usage", "email triage", "error"]
timestamp: 2026-12-23T20:30:32.958093+00:00
source: agentmemory
session_id: local-e2d3b61e70e9b47fa15f16b1e83f2bb1c5793e52a0d058e2c3d84d4c0c66efac
importance: 3
confidence: 1
---
# Summary

The cron-triggered email-reading loop passed an unsupported --no-headers flag to himalaya message read, causing all four message reads to fail with a usage error. The flag must be dropped and the command retried to actually fetch the messages.

## Facts
- Command tried: himalaya message read --account default <id> --no-headers for IDs 370020, 370013, 370023, 370099
- Himalaya CLI does not support --no-headers argument; usage is: himalaya message read --account <NAME> <ID>
- All four reads failed identically; exit_code 0 but every invocation returned usage error

## Concepts
- himalaya CLI usage
- email triage

_Importance: 3 · Confidence: 1_
