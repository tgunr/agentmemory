---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Ran terminal command to fetch recent emails from default and gmail accounts
resource: agentmemory://observation/obs_mxvvy0oo_0c12e298d54e
tags: ["himalaya email CLI", "envelope list", "terminal command", "commandrun"]
timestamp: 2026-12-20T13:32:13.937812+00:00
source: agentmemory
session_id: local-4fc0a22c307bd4ef14c6b4d0d8fe263b183b310fb4b05956a1b341bd7cac57e5
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to list recent email envelopes from two himalaya accounts (default and gmail), formatting the output to show sender, subject, and timestamp. The command completed successfully, showing recent inbox activity across both accounts with various timezone offsets in the dates.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope list --account default --page-size 8 and --account gmail --page-size 8
- Output parsed with awk using '┆' delimiter, printing fields 2, 4, and 5 (sender, subject, date)
- Default account recent senders include Kickstarter Pledges, Tangle, Medium Daily Digest, Internxt, and Kickstargogo
- Gmail account recent emails are mostly from davec@mac.com, plus Harvey Tools and Quora Digest
- Exit code was 0 with no error output

## Concepts
- himalaya email CLI
- envelope list
- terminal command

_Importance: 3 · Confidence: 1_
