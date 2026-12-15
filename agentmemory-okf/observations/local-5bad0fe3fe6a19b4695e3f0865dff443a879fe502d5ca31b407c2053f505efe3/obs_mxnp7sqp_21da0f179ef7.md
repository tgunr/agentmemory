---
type: Error
title: Command failure: himalaya message read
description: Terminal command execution error due to incorrect CLI arguments
resource: agentmemory://observation/obs_mxnp7sqp_21da0f179ef7
tags: ["CLI argument parsing", "himalaya CLI", "command line error", "error"]
timestamp: 2026-12-14T20:01:43.489557+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 3
confidence: 1
---
# Summary

The attempt to read a specific Gmail message via the Himalaya CLI failed because the --id flag is not supported in that position. The CLI expects the ID as a positional argument rather than a flagged argument.

## Facts
- Command executed: himalaya message read --account gmail --id 114478 --mailbox INBOX --json
- Error: unexpected argument '--id' found
- Correct usage pattern: himalaya message read --account <NAME> <ID>
- Exit code: 2

## Concepts
- CLI argument parsing
- himalaya CLI
- command line error

_Importance: 3 · Confidence: 1_
