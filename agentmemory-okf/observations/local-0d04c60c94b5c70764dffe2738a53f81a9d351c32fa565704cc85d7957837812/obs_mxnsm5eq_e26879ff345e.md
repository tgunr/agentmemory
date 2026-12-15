---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list emails from default and gmail accounts for a specific date
resource: agentmemory://observation/obs_mxnsm5eq_e26879ff345e
tags: ["CLI syntax error", "himalaya email client", "envelope listing", "commandrun"]
timestamp: 2026-12-14T21:36:51.938596+00:00
source: agentmemory
session_id: local-0d04c60c94b5c70764dffe2738a53f81a9d351c32fa565704cc85d7957837812
importance: 3
confidence: 1
---
# Summary

The user attempted to filter email envelopes by date using a syntax that the himalaya CLI rejected. The command failed for both the default and gmail accounts, indicating a syntax error in how date filtering is implemented in himalaya.

## Facts
- Command attempted: himalaya envelope list --account [account] --mailbox INBOX 'date 2026-12-14'
- Error: unexpected argument 'date 2026-12-14' found
- The himalaya CLI does not recognize the date string as a valid positional argument or flag in this context

## Concepts
- CLI syntax error
- himalaya email client
- envelope listing

_Importance: 3 · Confidence: 1_
