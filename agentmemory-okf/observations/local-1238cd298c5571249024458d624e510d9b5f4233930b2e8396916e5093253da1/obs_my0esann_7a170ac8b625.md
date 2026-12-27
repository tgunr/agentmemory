---
type: CommandRun
title: himalaya message read failed with unsupported --preview flag
description: post_tool_call hook captured terminal execution error
resource: agentmemory://observation/obs_my0esann_7a170ac8b625
tags: ["himalaya email client", "terminal command execution", "CLI argument parsing error", "commandrun"]
timestamp: 2026-12-23T17:30:44.339819+00:00
source: agentmemory
session_id: local-1238cd298c5571249024458d624e510d9b5f4233930b2e8396916e5093253da1
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read email message 370020 using the himalaya CLI with an unsupported --preview flag. The command failed with a usage error because himalaya message read only accepts an account name and message ID. The shell pipeline reported exit code 0 despite the application-level error.

## Facts
- Command executed: /opt/homebrew/bin/himalaya message read --account default --preview 370020 piped through sed and head
- Error returned: unexpected argument '--preview' found; correct usage is himalaya message read --account <NAME> <ID>
- Shell pipeline exit code: 0; command duration: 304 ms
- Tool call ID: call_b99757ae636f0c0b96aa6b08

## Concepts
- himalaya email client
- terminal command execution
- CLI argument parsing error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
