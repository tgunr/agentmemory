---
type: CommandRun
title: List top email senders from two accounts
description: Ran a bash loop querying himalaya envelopes for default and gmail INBOX
resource: agentmemory://observation/obs_my37j74r_bc7610d4b12e
tags: ["himalaya email CLI", "email sender frequency analysis", "bash command execution", "commandrun"]
timestamp: 2026-12-25T16:31:01.083875+00:00
source: agentmemory
session_id: local-ccf9017ad2117e717deaa7c0b3ce45a9a850ee9dc8a79dc259059b0e3697c5b2
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to summarize the top 40 email senders from the INBOX of two email accounts (default and gmail) using the himalaya CLI tool. The output was truncated after showing the sender frequency counts for both accounts. This is a read-only inspection operation with no file modifications.

## Facts
- Command used himalaya envelope list for accounts "default" and "gmail", INBOX, page-size 100, JSON output
- Default account top sender: davec@carltontc.com with 16 messages
- Gmail account top sender: davec@mac.com with 59 messages
- Notable default senders include T-Mobile (5), Kickstargogo (4), USAA (3+2+1)
- Notable gmail senders include Quora Digest (5+4), VoIP.ms (3), MyMiniFactory (3)
- Command completed successfully with status ok and duration 2601 ms
- Task ID: cron:4146a8cc1cca:7e932a064625441188e8f0e2ef3250e4

## Concepts
- himalaya email CLI
- email sender frequency analysis
- bash command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
