---
type: CommandRun
title: List Himalaya email envelopes
description: Retrieving recent email messages via himalaya CLI
resource: agentmemory://observation/obs_mttoxnhk_560806d01b45
tags: ["IMAP protocol", "CLI email client", "imap_client warnings", "commandrun"]
timestamp: 2026-09-09T06:01:37.825713+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_010039
importance: 2
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes using the himalaya CLI. The output shows several IMAP protocol warnings but successfully displays a table of recent emails including subjects, senders, and dates.

## Facts
- Command used: himalaya envelope list --account default
- Output contains warnings from imap_codec and imap_client regarding missing text and unsolicited HIGHESTMODSEQ responses
- Email IDs range from 112119 to 112129 in the visible slice

## Concepts
- IMAP protocol
- CLI email client
- imap_client warnings

_Importance: 2 · Confidence: 1_
