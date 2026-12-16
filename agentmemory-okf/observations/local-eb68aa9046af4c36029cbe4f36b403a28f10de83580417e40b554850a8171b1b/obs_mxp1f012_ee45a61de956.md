---
type: CommandRun
title: Himalaya CLI command failed
description: Attempted to list envelopes with a limit flag
resource: agentmemory://observation/obs_mxp1f012_ee45a61de956
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T18:31:01.094790+00:00
source: agentmemory
session_id: local-eb68aa9046af4c36029cbe4f36b403a28f10de83580417e40b554850a8171b1b
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes using the '--limit' flag failed because the himalaya CLI does not support that argument for the envelope list command. The user needs to revise the command to follow the correct syntax provided in the error message.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default --limit 5
- Error: unexpected argument '--limit' found
- Valid usage: himalaya envelope list --account <NAME>
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
