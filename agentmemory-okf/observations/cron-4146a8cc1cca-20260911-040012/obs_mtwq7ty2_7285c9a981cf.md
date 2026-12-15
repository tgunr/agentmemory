---
type: CommandRun
title: List Himalaya envelopes
description: Retrieving recent email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtwq7ty2_7285c9a981cf
tags: ["IMAP protocol", "himalaya CLI", "envelope listing", "imap_codec", "commandrun"]
timestamp: 2026-09-11T09:00:50.902095+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_040012
importance: 2
confidence: 1
---
# Summary

The user attempted to list recent email envelopes using the himalaya CLI tool. While the command executed successfully, the output shows several IMAP codec and client warnings and no specific email rows were returned in the table.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-11
- Output contains IMAP protocol warnings regarding missing text and untagged responses
- HIGHESTMODSEQ is reported as 15426098
- The command returned an empty table structure for the recent period

## Concepts
- IMAP protocol
- himalaya CLI
- envelope listing
- imap_codec

_Importance: 2 · Confidence: 1_
