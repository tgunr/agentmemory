---
type: CommandRun
title: List recent Himalaya envelopes
description: Checking recent email envelopes using himalaya CLI
resource: agentmemory://observation/obs_mtvat348_6c4ae42121d1
tags: ["IMAP protocol", "himalaya CLI", "email envelopes", "imap_codec", "commandrun"]
timestamp: 2026-09-10T09:01:42.530138+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_040053
importance: 2
confidence: 1
---
# Summary

The user ran a command to list the 15 most recent email envelopes via the himalaya CLI. The output contains several IMAP protocol warnings but successfully displays a table of recent emails including subject, sender, and date.

## Facts
- Command executed: himalaya envelope list --account default -s 15
- IMAP warnings observed regarding missing text rectification and unsolicited HIGHESTMODSEQ responses
- Retrieved recent envelope IDs: 112148, 112135, 112134, 112129, 112124, 112112, 112095, 112091, 112090, 112085, 112084, 112075, 112074, 112070

## Concepts
- IMAP protocol
- himalaya CLI
- email envelopes
- imap_codec

_Importance: 2 · Confidence: 1_
