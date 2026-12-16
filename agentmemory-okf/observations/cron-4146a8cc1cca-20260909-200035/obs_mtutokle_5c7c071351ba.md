---
type: CommandRun
title: List Himalaya Envelopes
description: Retrieving recent email envelopes using himalaya CLI
resource: agentmemory://observation/obs_mtutokle_5c7c071351ba
tags: ["IMAP", "CLI", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-09-10T01:02:18.414908+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_200035
importance: 2
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes via the himalaya CLI. The output includes recent email subjects and metadata, though it also shows several IMAP client warnings during the connection phase.

## Facts
- Command used: himalaya envelope list --account default --page-size 10
- The command encountered IMAP warnings regarding unsolicited status responses and missing UNSEEN OK responses
- HIGHESTMODSEQ is 15420971
- Displayed 10 most recent envelopes with IDs ranging from 112142 to 112151

## Concepts
- IMAP
- CLI
- email envelope
- himalaya

_Importance: 2 · Confidence: 1_
