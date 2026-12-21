---
type: Error
title: himalaya CLI rejects --output flag in both subcommands
description: Attempt to list mail accounts and recent envelopes via himalaya failed with exit code 2
resource: agentmemory://observation/obs_mwnmbaon_ed9450dbc897
tags: ["himalaya CLI", "email envelope listing", "CLI argument error", "email account enumeration", "error"]
timestamp: 2026-11-19T14:00:45.525167+00:00
source: agentmemory
session_id: local-80bbd7d1e1f2fee3cc61e6d12df67e30ab4cd1f8023f1d08ec90ac04ce5c960e
importance: 2
confidence: 1
---
# Summary

The himalaya email CLI was invoked to enumerate accounts and list envelopes after 2026-11-17, but both subcommands rejected the "--output" argument with exit code 2. The fix is to drop "--output json" (and likely check himalaya's actual output-format flag, e.g. a global/config-based setting or --help) before retrying the account and envelope listing queries.

## Facts
- Command run: himalaya --output json account list; himalaya envelope list --account default --output json --page-size 40 after 2026-11-17
- Both invocations failed with "error: unexpected argument '--output' found"
- Exit code 2; stderr reported no other error, timeout was 60s
- ACCOUNT list usage hint: Usage: himalaya [OPTIONS] [COMMAND]
- Envelope list usage hint: Usage: himalaya envelope list --account <NAME>
- The envelope list subcommand accepts --account <NAME> but not --output
- Query filter intent was "after 2026-11-17" with --page-size 40 on account "default"

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument error
- email account enumeration

_Importance: 2 · Confidence: 1_
