---
type: CommandRun
title: List Himalaya envelopes
description: Running himalaya envelope list for the default account
resource: agentmemory://observation/obs_mtqw63o0_d5bc6e16f934
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "untagged response", "commandrun"]
timestamp: 2026-09-07T07:00:50.826246+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_020007
importance: 2
confidence: 1
---
# Summary

The user queried the Himalaya CLI to list email envelopes for a specific date. The command returned one email but also triggered several IMAP protocol warnings related to the imap_codec and task resolver.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-07
- One email found with ID 112095
- IMAP warnings detected regarding missing text in codec and unsolicited HIGHESTMODSEQ status
- Subject: "Why did the Yamato only shoot down 10 planes before sinking when it had 162 AA guns excluding escorts?"

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- untagged response

_Importance: 2 · Confidence: 1_
