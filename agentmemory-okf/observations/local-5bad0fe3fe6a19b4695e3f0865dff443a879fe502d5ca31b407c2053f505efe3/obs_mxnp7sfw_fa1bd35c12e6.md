---
type: Error
title: Terminal Command Failure: Himalaya CLI Syntax Error
description: Attempting to read a specific message using himalaya
resource: agentmemory://observation/obs_mxnp7sfw_fa1bd35c12e6
tags: ["CLI argument parsing", "himalaya CLI", "command line syntax", "error"]
timestamp: 2026-12-14T20:01:43.100885+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 3
confidence: 1
---
# Summary

The attempt to read a specific message failed because the --id flag was used incorrectly. The himalaya CLI expects the message ID as a positional argument rather than a flagged argument.

## Facts
- Command executed: himalaya message read --account default --id 368773 --mailbox INBOX --json
- Error: unexpected argument '--id' found
- Correct usage syntax: himalaya message read --account <NAME> <ID>
- Exit code: 2

## Concepts
- CLI argument parsing
- himalaya CLI
- command line syntax

_Importance: 3 · Confidence: 1_
