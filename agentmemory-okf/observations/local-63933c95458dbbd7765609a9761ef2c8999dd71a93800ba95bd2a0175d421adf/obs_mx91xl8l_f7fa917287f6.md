---
type: Error
title: Terminal Command Failure: himalaya CLI syntax error
description: Attempted to list envelopes using incorrect flag syntax
resource: agentmemory://observation/obs_mx91xl8l_f7fa917287f6
tags: ["CLI syntax error", "himalaya CLI", "JSON output flag", "error"]
timestamp: 2026-12-04T14:01:09.573222+00:00
source: agentmemory
session_id: local-63933c95458dbbd7765609a9761ef2c8999dd71a93800ba95bd2a0175d421adf
importance: 3
confidence: 1
---
# Summary

The user attempted to execute a compound shell command using the himalaya CLI to list envelopes with specific filters and JSON output. The command failed because the '-o' flag is not recognized by the himalaya tool in the provided position.

## Facts
- Command used: himalaya -o json envelope list --account default --page-size 50 date 2026-12-04; himalaya -o json envelope list --account default --page-size 30 date 2026-12-03 and not flag seen
- Error: unexpected argument '-o' found
- Exit code: 2

## Concepts
- CLI syntax error
- himalaya CLI
- JSON output flag

_Importance: 3 · Confidence: 1_
