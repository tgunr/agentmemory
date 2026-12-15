---
type: Error
title: CLI Syntax Error: himalaya message read
description: Command failed due to incorrect argument usage
resource: agentmemory://observation/obs_mxnp7sal_654163de5ea0
tags: ["CLI argument parsing", "himalaya CLI", "command line syntax error", "error"]
timestamp: 2026-12-14T20:01:42.909130+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 3
confidence: 1
---
# Summary

The attempt to read a Gmail message using the himalaya CLI failed because the --id flag was used incorrectly. The tool expects the message ID as a positional argument rather than a flagged argument.

## Facts
- Command executed: himalaya message read --account gmail --id 114476 --mailbox INBOX --json 2&>1
- Error: unexpected argument '--id' found
- Correct usage pattern: himalaya message read --account <NAME> <ID>
- Exit code: 2

## Concepts
- CLI argument parsing
- himalaya CLI
- command line syntax error

_Importance: 3 · Confidence: 1_
