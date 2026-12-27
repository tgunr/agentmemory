---
type: CommandRun
title: Himalaya envelope list failed due to invalid date argument
description: Checked himalaya version and attempted to list today's envelopes for default and gmail accounts
resource: agentmemory://observation/obs_my1xf4d9_d6863a7e0a84
tags: ["Himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-24T19:00:08.541860+00:00
source: agentmemory
session_id: local-a06448ce861a45283ae46ec7c8cbd83f47a41e90e7023bdb75923b046631e455
importance: 3
confidence: 1
---
# Summary

The agent checked the installed Himalaya version and tried listing envelopes for 2026-12-24 using both default and gmail accounts. Himalaya v2.1.0 did not accept the "date" positional argument, so both listing attempts failed before retrieving any mail. A corrected Himalaya CLI syntax is needed for date filtering.

## Facts
- Himalaya v2.1.0 is installed with SMTP, IMAP, JMAP, Gmail, Maildir, and other features enabled
- The command passed "date 2026-12-24" as positional arguments to "himalaya envelope list"
- Himalaya rejected "date" as an unexpected argument for both default and gmail accounts
- No envelope data was returned

## Concepts
- Himalaya CLI
- email envelope listing

_Importance: 3 · Confidence: 1_
