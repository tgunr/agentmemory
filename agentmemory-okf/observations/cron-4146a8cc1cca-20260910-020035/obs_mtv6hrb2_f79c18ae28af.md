---
type: CommandRun
title: List Himalaya email envelopes
description: Checking email account status via himalaya CLI
resource: agentmemory://observation/obs_mtv6hrb2_f79c18ae28af
tags: ["IMAP protocol", "email client", "imap_client", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-10T07:00:55.546132+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_020035
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for the default account using the himalaya CLI. The command returned several IMAP-related warnings regarding codec rectification and untagged responses, and the resulting list was empty.

## Facts
- Command executed: himalaya envelope list --account default
- IMAP warnings detected: missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ reported as 15421002
- The envelope list table header was returned but no rows were present in the head output

## Concepts
- IMAP protocol
- email client
- imap_client
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
