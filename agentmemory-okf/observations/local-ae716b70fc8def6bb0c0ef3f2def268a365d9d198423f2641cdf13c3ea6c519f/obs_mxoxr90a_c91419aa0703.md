---
type: CommandRun
title: Failed himalaya message read command
description: Attempted to read specific Gmail messages with headers
resource: agentmemory://observation/obs_mxoxr90a_c91419aa0703
tags: ["CLI argument error", "himalaya CLI", "Gmail integration", "commandrun"]
timestamp: 2026-12-15T16:48:34.138196+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 3
confidence: 1
---
# Summary

A shell loop attempting to extract specific headers from Gmail messages using the himalaya tool failed because the tool does not support the --header flag in the message read command. The command syntax must be corrected to follow the tool's expected usage.

## Facts
- Command attempted to use multiple --header flags with 'himalaya message read'
- The 'himalaya' CLI rejected the '--header' argument as unexpected
- Targeted message IDs: 174526, 174524, 174523, 174521, 174520, 174518
- Correct usage pattern identified: himalaya message read --account <NAME> --mailbox <NAME> <ID>

## Concepts
- CLI argument error
- himalaya CLI
- Gmail integration

_Importance: 3 · Confidence: 1_
