---
type: Error
title: Command failure: himalaya message read
description: Incorrect argument usage in terminal command
resource: agentmemory://observation/obs_mxnp7sky_5b69f6c17f50
tags: ["CLI argument parsing", "himalaya CLI", "error"]
timestamp: 2026-12-14T20:01:43.282479+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 3
confidence: 1
---
# Summary

The attempt to read a specific message via the himalaya CLI failed because the --id flag was used incorrectly. The tool expects the ID as a positional argument rather than a flagged argument.

## Facts
- Command attempted: himalaya message read --account default --id 368821 --mailbox INBOX --json
- Error: unexpected argument '--id' found
- Correct usage pattern: himalaya message read --account <NAME> <ID>
- Exit code: 2

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
