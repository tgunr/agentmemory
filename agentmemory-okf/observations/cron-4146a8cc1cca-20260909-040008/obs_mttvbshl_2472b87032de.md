---
type: CommandRun
title: List email envelopes via Himalaya
description: Running himalaya envelope list for the default account
resource: agentmemory://observation/obs_mttvbshl_2472b87032de
tags: ["IMAP protocol", "CLI email client", "himalaya", "envelope list", "commandrun"]
timestamp: 2026-09-09T09:00:35.180876+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_040008
importance: 3
confidence: 1
---
# Summary

The user executed a command to list the most recent 50 email envelopes in JSON format using the Himalaya CLI. The output shows a list of emails with metadata like subject, sender, and flags, though several IMAP protocol warnings were logged during the process.

## Facts
- Command executed: himalaya envelope list --account default -o json -s 50
- Output includes several warnings related to imap_codec and imap_client (missing text, unsolicited responses, missing UNSEEN OK response)
- Retrieved email IDs: 112129, 112124, 112112, 112103, 112102, 112101, 112099, 112098, 112095, 112091, 112090
- Email subjects include Anker support, Kilo (substack), Quora, and GitHub notifications

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- envelope list

## Files
- `none`

_Importance: 3 · Confidence: 1_
