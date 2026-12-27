---
type: CommandRun
title: List junk/spam mailboxes via himalaya CLI
description: Ran himalaya mailbox list for default and gmail accounts
resource: agentmemory://observation/obs_my3ybci6_2fc3629fc364
tags: ["himalaya CLI", "mailbox list", "junk/spam folders", "commandrun"]
timestamp: 2026-12-26T05:00:44.430461+00:00
source: agentmemory
session_id: local-625607b972730e8b5cbe287442444d975ea16e1318e315fc0c40554fa0606557
importance: 3
confidence: 1
---
# Summary

Executed a terminal command using the himalaya CLI to list mailboxes matching junk or spam patterns for both the default and gmail email accounts. The default account returned a single Junk mailbox, while gmail returned Junk and [Gmail]/Spam. The command completed successfully with exit code 0.

## Facts
- Command executed: /opt/homebrew/bin/himalaya mailbox list --account default 2>&1 | grep -i -E "junk|spam"; echo "=== gmail"; /opt/homebrew/bin/himalaya mailbox list --account gmail 2>&1 | grep -i -E "junk|spam"
- Default account returned mailbox: Junk
- Gmail account returned mailboxes: Junk and [Gmail]/Spam
- Exit code: 0, status: ok, duration: 1345ms
- Task ID: cron:4146a8cc1cca:637f9bac01934cffaac668b7b6f3f44e

## Concepts
- himalaya CLI
- mailbox list
- junk/spam folders

_Importance: 3 · Confidence: 1_
