---
type: CommandRun
title: List Himalaya email envelopes
description: Retrieving recent email messages via himalaya CLI
resource: agentmemory://observation/obs_mttmrvbx_17badf7c7b39
tags: ["imap protocol", "email envelope", "himalaya CLI", "IMAP untagged response", "commandrun"]
timestamp: 2026-09-09T05:01:08.822650+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_000029
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the most recent email envelopes using the himalaya tool. The output shows successful retrieval of metadata but also reveals IMAP protocol warnings from the imap_client.

## Facts
- Command used: himalaya envelope list --account default --page-size 5
- Displayed 5 recent email envelopes with IDs ranging from 112125 to 112129
- Envelopes include subjects related to Anker support, Ground News, Quora, and a GitHub workflow failure
- IMAP client warnings present: unsolicited HIGHESTMODSEQ response and missing UNSEEN OK untagged response

## Concepts
- imap protocol
- email envelope
- himalaya CLI
- IMAP untagged response

_Importance: 2 · Confidence: 1_
