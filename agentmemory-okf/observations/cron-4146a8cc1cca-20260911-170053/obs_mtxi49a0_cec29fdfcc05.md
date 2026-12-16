---
type: CommandRun
title: List recent email envelopes
description: Using himalaya CLI to fetch recent inbox messages
resource: agentmemory://observation/obs_mtxi49a0_cec29fdfcc05
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_client", "commandrun"]
timestamp: 2026-09-11T22:01:53.394395+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_170053
importance: 2
confidence: 1
---
# Summary

The user attempted to list the last 30 email envelopes from the INBOX using the himalaya CLI. While the command executed, it produced several IMAP protocol warnings and returned an empty list for the specified date range.

## Facts
- Command: himalaya envelope list -f INBOX -a default after 2026-09-11
- The command returned warnings related to imap_codec and imap_client regarding missing text and untagged responses
- The output table for ID, FLAGS, SUBJECT, FROM, and DATE was empty
- HIGHESTMODSEQ is 15432040

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_client

_Importance: 2 · Confidence: 1_
