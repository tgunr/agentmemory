---
type: CommandRun
title: List email envelopes via Himalaya
description: Executing himalaya envelope list command
resource: agentmemory://observation/obs_mtyuamss_389634ca9558
tags: ["IMAP protocol", "email client", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-12T20:30:32.422274+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_153015
importance: 2
confidence: 1
---
# Summary

The user queried the email client 'himalaya' to list envelopes for the current date. The command succeeded despite several IMAP protocol warnings, returning a table of recent email subjects, senders, and timestamps.

## Facts
- Command: himalaya envelope list --account default date 2026-09-12
- The output contains several IMAP protocol warnings (imap_codec and imap_client) regarding missing text and untagged responses.
- Recent emails include system alerts from Netdata Cloud and billing notifications from OpenAI.
- Email IDs range from 112196 to 112208.

## Concepts
- IMAP protocol
- email client
- himalaya CLI
- imap_codec

## Files
- `none`

_Importance: 2 · Confidence: 1_
