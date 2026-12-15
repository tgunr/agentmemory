---
type: CommandRun
title: List Himalaya mail envelopes
description: Executing himalaya CLI to retrieve email envelope data
resource: agentmemory://observation/obs_mtuk017d_4817f95baf36
tags: ["IMAP protocol", "email envelope", "CLI", "himalaya", "commandrun"]
timestamp: 2026-09-09T20:31:17.011177+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_153052
importance: 3
confidence: 1
---
# Summary

The user ran a command to list email envelopes using the Himalaya CLI. The output provided a list of recent emails in JSON format along with some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default -o json
- Output contains a JSON array of email envelopes with IDs, subjects, senders, and dates
- IMAP warnings detected regarding missing text and unsolicited HIGHESTMODSEQ responses
- Recent emails include subjects from Nextdoor, Suno, Basic Memory, VEVOR, Total Phase, Quora, and Netdata Cloud

## Concepts
- IMAP protocol
- email envelope
- CLI
- himalaya

## Files
- `none`

_Importance: 3 · Confidence: 1_
