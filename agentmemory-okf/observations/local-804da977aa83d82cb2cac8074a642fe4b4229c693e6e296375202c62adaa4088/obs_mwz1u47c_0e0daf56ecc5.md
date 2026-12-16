---
type: CommandRun
title: Terminal command failed due to invalid argument
description: Attempted to list himalaya envelopes with invalid flags
resource: agentmemory://observation/obs_mwz1u47c_0e0daf56ecc5
tags: ["CLI argument error", "himalaya CLI", "shell command execution", "commandrun"]
timestamp: 2026-11-27T14:00:45.768706+00:00
source: agentmemory
session_id: local-804da977aa83d82cb2cac8074a642fe4b4229c693e6e296375202c62adaa4088
importance: 3
confidence: 1
---
# Summary

The user attempted to check for installed binaries and list himalaya envelopes using the --output flag. The command failed because the himalaya CLI does not support the --output argument in the envelope list context.

## Facts
- Command executed: command -v gws; command -v icalBuddy; date; himalaya envelope list --account default --page-size 40 --output json date 2026-11-27
- Error: unexpected argument '--output' found
- himalaya CLI usage expects: himalaya envelope list --account <NAME> --page-size <N>
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI
- shell command execution

_Importance: 3 · Confidence: 1_
