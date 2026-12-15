---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying IMAP envelopes for the default account
resource: agentmemory://observation/obs_mtt4jb62_ec2b38fa4c53
tags: ["IMAP protocol", "email envelope", "MODSEQ", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T20:30:36.354355+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_153011
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya CLI. The command returned a list of recent emails along with several IMAP protocol warnings regarding missing text and unsolicited responses.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-08
- Output contains warnings related to imap_codec and imap_client (missing text/unsolicited status)
- Highest MODSEQ identified as 15415661
- Retrieved email IDs include 112121, 112120, 112119, and 112112

## Concepts
- IMAP protocol
- email envelope
- MODSEQ
- himalaya CLI

_Importance: 2 · Confidence: 1_
