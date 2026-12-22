---
type: CommandRun
title: List Junk emails via himalaya for default and gmail accounts
description: terminal post_tool_call hook
resource: agentmemory://observation/obs_mxvoemgy_2185f82717a7
tags: ["himalaya email CLI", "IMAP Junk folder", "envelope listing", "commandrun"]
timestamp: 2026-12-20T10:01:11.740948+00:00
source: agentmemory
session_id: local-122d39125814ea73d7852678eafd6a1fc9053034919f2f3febf56106536660b2
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list envelopes in the Junk folder for two accounts. The default account contained 8 recent junk messages, mostly promotional/spam, while Gmail's Junk folder was empty. This was a routine email status check.

## Facts
- Ran himalaya envelope list for account default and gmail in Junk mailbox with page-size 8
- Default account Junk had 8 flagged (*) messages dated 2026-12-20 from History Facts, Temu (3), SimplifyEm, Nerve Health Insider, Big-Pharma 122, The Beauty Science Desk
- Gmail Junk folder was empty (no rows)
- Exit code 0, no error

## Concepts
- himalaya email CLI
- IMAP Junk folder
- envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
