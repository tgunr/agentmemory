---
type: CommandRun
title: Himalaya email search for deadline messages across two accounts
description: Searched default and Gmail INBOXes for emails after 2026-12-21 containing "deadline"
resource: agentmemory://observation/obs_mxzvjvmn_68848470769e
tags: ["himalaya CLI", "email search", "IMAP envelope search", "commandrun"]
timestamp: 2026-12-23T08:32:18.911478+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 3
confidence: 1
---
# Summary

A terminal command searched two himalaya email accounts for messages after December 21, 2026 containing the word "deadline" in the body. The default account had one email from Monk JCB, while the Gmail account had a thread of 16 "Re: Hermes Agent" replies from davec@mac.com. The search completed without errors.

## Facts
- Command ran /opt/homebrew/bin/himalaya envelope search on accounts "default" and "gmail"
- Search query: 'after 2026-12-21 and body deadline', page size 20
- Default account returned 1 message: ID 369982, subject "Buy Yellow. Save Green. Before Year-End.", from Monk JCB, dated 2026-12-22 17:44+00:00
- Gmail account returned 16 messages, all "Re: Hermes Agent" from davec@mac.com, dated 2026-12-22 to 2026-12-23 02:01-06:00
- Command completed successfully with exit_code 0 and duration 2589 ms

## Concepts
- himalaya CLI
- email search
- IMAP envelope search

_Importance: 3 · Confidence: 1_
