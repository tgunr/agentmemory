---
type: CommandRun
title: List Himalaya envelopes
description: Querying recent email envelopes via terminal
resource: agentmemory://observation/obs_mtr6wm01_c39a7bc79372
tags: ["IMAP", "email envelopes", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-09-07T12:01:23.803244+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_070027
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account created after 2026-09-07. The command executed successfully but returned IMAP-related warnings and an empty table, indicating no matching envelopes were found or there were communication issues with the IMAP server.

## Facts
- Command used: himalaya envelope list --account default "after 2026-09-07"
- Output contains IMAP codec warnings regarding missing text and untagged responses
- The command returned a header for an email list table but no email rows
- HIGHESTMODSEQ is 15409986

## Concepts
- IMAP
- email envelopes
- himalaya
- imap_codec

_Importance: 3 · Confidence: 1_
