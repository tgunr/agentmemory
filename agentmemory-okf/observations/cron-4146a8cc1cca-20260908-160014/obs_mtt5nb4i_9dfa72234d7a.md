---
type: discovery
title: himalaya CLI IMAP query syntax rules
description: Learning correct flag positioning and filtering for himalaya CLI
resource: agentmemory://observation/obs_mtt5nb4i_9dfa72234d7a
tags: ["himalaya CLI", "IMAP query syntax", "command line argument ordering", "cron job automation", "discovery"]
timestamp: 2026-09-08T21:01:42.543027+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_160014
importance: 4
confidence: 1
---
# Summary

The user discovered the specific command-line argument ordering required for the himalaya CLI to output JSON correctly. This is critical for the email-inbox-triage cron job to parse output without syntax errors.

## Facts
- The -o json flag must be placed before the subcommand (e.g., `himalaya -o json ...`).
- Exact day filtering is achieved using `date <yyyy-mm-dd>` within the query string.
- WARN lines regarding HIGHESTMODSEQ or UNSEEN are non-critical noise and can be ignored.

## Concepts
- himalaya CLI
- IMAP query syntax
- command line argument ordering
- cron job automation

_Importance: 4 · Confidence: 1_
