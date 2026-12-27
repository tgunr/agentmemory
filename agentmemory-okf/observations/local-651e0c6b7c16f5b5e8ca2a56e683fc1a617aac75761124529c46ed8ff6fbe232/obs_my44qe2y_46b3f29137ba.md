---
type: CommandRun
title: Himalaya envelope list rejected --folder argument
description: Attempted to list newest emails for gmail and default accounts
resource: agentmemory://observation/obs_my44qe2y_46b3f29137ba
tags: ["Himalaya CLI", "email envelope listing", "CLI argument compatibility", "commandrun"]
timestamp: 2026-12-26T08:00:24.010399+00:00
source: agentmemory
session_id: local-651e0c6b7c16f5b5e8ca2a56e683fc1a617aac75761124529c46ed8ff6fbe232
importance: 3
confidence: 1
---
# Summary

The terminal attempt to fetch recent inbox envelopes failed because this installed Himalaya version does not support the --folder flag. The correct invocation needs to be determined from --help or another folder selection method before email listing can succeed.

## Facts
- Command used himalaya envelope list --account gmail --folder INBOX --page-size 6 and --account default --folder INBOX --page-size 4
- Both invocations failed with "error: unexpected argument '--folder' found"
- Usage shown was himalaya envelope list --account <NAME>
- Process exit code was 0 despite command errors

## Concepts
- Himalaya CLI
- email envelope listing
- CLI argument compatibility

_Importance: 3 · Confidence: 1_
