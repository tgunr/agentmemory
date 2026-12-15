---
type: Error
title: CLI Syntax Error: himalaya message read
description: Failed to read gmail message due to incorrect argument usage
resource: agentmemory://observation/obs_mxnp7s4g_68492a2a7f35
tags: ["CLI syntax error", "positional arguments", "himalaya CLI", "error"]
timestamp: 2026-12-14T20:01:42.688360+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 3
confidence: 1
---
# Summary

The attempt to read a specific Gmail message using the himalaya CLI failed because the --id flag was used incorrectly. The user needs to pass the message ID as a positional argument rather than a named flag.

## Facts
- Command attempted: himalaya message read --account gmail --id 114477 --mailbox INBOX --json
- Error: unexpected argument '--id' found
- Correct usage: himalaya message read --account <NAME> <ID>
- The tool does not use a --id flag; the ID must be a positional argument

## Concepts
- CLI syntax error
- positional arguments
- himalaya CLI

_Importance: 3 · Confidence: 1_
