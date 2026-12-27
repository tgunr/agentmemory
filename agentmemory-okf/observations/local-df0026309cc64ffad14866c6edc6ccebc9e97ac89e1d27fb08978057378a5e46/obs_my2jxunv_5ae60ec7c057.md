---
type: CommandRun
title: himalaya CLI lists 10 Junk emails
description: Terminal executed himalaya envelope list on default account Junk mailbox
resource: agentmemory://observation/obs_my2jxunv_5ae60ec7c057
tags: ["himalaya CLI", "email envelope listing", "junk mailbox", "commandrun"]
timestamp: 2026-12-25T05:30:33.979677+00:00
source: agentmemory
session_id: local-df0026309cc64ffad14866c6edc6ccebc9e97ac89e1d27fb08978057378a5e46
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list the 10 most recent messages in the Junk mailbox of the default email account. The command completed successfully with exit code 0 and returned a bordered table showing each email's ID, flags, subject, sender, date, and size. All messages are recent spam/junk mail from December 24-25, 2026.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list -a default -m Junk -s 10 -w 160
- Exit code: 0, no error, status ok
- 10 emails returned with IDs 267832 through 267841
- Emails dated 2026-12-24 to 2026-12-25
- Senders include ConservativeSense.com, paramount++, VEVOR Home Store, Fabletics, TikTok Shop, Neuropathy Relief

## Concepts
- himalaya CLI
- email envelope listing
- junk mailbox

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
