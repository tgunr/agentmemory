---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list emails for 2026-12-14 using himalaya CLI
resource: agentmemory://observation/obs_mxnxr829_ec5cc9f46cab
tags: ["CLI argument error", "himalaya CLI", "email envelope", "commandrun"]
timestamp: 2026-12-15T00:00:46.737295+00:00
source: agentmemory
session_id: local-efbb9f64c15683faa42e91ea2af5a12c49cb31e7bb5f8ce8b67f308283d789c0
importance: 3
confidence: 1
---
# Summary

The user attempted to filter email envelopes by date using the himalaya CLI, but the command failed because 'date' is an invalid argument for the 'envelope list' subcommand. This indicates a syntax error in the CLI usage that needs to be corrected.

## Facts
- Command executed: himalaya envelope list --account [default/gmail] --mailbox INBOX --json date 2026-12-14
- Error message: unexpected argument 'date' found
- The himalaya CLI does not support a 'date' argument in the envelope list command

## Concepts
- CLI argument error
- himalaya CLI
- email envelope

_Importance: 3 · Confidence: 1_
