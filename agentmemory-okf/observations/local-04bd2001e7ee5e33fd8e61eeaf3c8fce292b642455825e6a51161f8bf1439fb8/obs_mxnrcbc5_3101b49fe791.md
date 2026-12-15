---
type: CommandRun
title: Terminal command failure: himalaya envelope list
description: Attempted to list IMAP envelopes with incorrect arguments
resource: agentmemory://observation/obs_mxnrcbc5_3101b49fe791
tags: ["CLI argument error", "himalaya IMAP client", "command line syntax", "commandrun"]
timestamp: 2026-12-14T21:01:13.445880+00:00
source: agentmemory
session_id: local-04bd2001e7ee5e33fd8e61eeaf3c8fce292b642455825e6a51161f8bf1439fb8
importance: 3
confidence: 1
---
# Summary

The user attempted to list the last 3 messages in the INBOX using himalaya, but the command failed because the '-n' flag is not a valid argument for the 'envelope list' subcommand. The tool output provides usage guidance to correct the syntax.

## Facts
- Command executed: himalaya -a default envelope list -n 3 INBOX 2&>1 | head -40
- Error: unexpected argument '-n' found
- himalaya usage requires specific options for the envelope list command

## Concepts
- CLI argument error
- himalaya IMAP client
- command line syntax

_Importance: 3 · Confidence: 1_
