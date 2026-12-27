---
type: CommandRun
title: himalaya message read rejects unsupported -w flag
description: Terminal command attempted to read emails with invalid width option
resource: agentmemory://observation/obs_mxwt56xm_77bed1a58929
tags: ["himalaya CLI", "command-line arguments", "commandrun"]
timestamp: 2026-12-21T05:01:35.962372+00:00
source: agentmemory
session_id: local-715e281d1d1f07d6f2fee558a2067f39086af1f7eb0539d706a42a7a01b68041
importance: 4
confidence: 1
---
# Summary

The terminal tool executed a command to read two email messages via himalaya, passing an unsupported -w 120 flag. Both himalaya invocations returned argument errors, indicating the flag is invalid for the message read subcommand. The overall command exited with code 0, masking the individual failures.

## Facts
- Command ran himalaya message read for message ID 114818 on gmail account and 369824 on default account
- Both invocations failed with "error: unexpected argument '-w' found" because -w is not a valid option for himalaya message read
- Shell pipeline exit code was 0 despite himalaya errors; tool duration was 211 ms

## Concepts
- himalaya CLI
- command-line arguments

_Importance: 4 · Confidence: 1_
