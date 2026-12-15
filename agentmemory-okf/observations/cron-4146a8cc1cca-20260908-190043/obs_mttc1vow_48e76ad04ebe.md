---
type: CommandRun
title: List Himalaya email envelopes
description: Checking recent email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mttc1vow_48e76ad04ebe
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-09T00:01:00.076054+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_190043
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the current date using the himalaya CLI. The command returned several IMAP protocol warnings related to response rectification and missing untagged responses.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-09
- IMAP warnings detected: missing text in response, unsolicited HIGHESTMODSEQ, and missing UNSEEN OK untagged response
- The envelope list table header was generated but no rows were returned in the output snippet

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- imap_codec

_Importance: 3 · Confidence: 1_
