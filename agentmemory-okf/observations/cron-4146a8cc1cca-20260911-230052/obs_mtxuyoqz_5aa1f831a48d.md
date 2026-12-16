---
type: CommandRun
title: List Himalaya envelopes
description: Executing himalaya envelope list command via terminal
resource: agentmemory://observation/obs_mtxuyoqz_5aa1f831a48d
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "envelope list", "commandrun"]
timestamp: 2026-09-12T04:01:28.515807+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_230052
importance: 3
confidence: 1
---
# Summary

The user attempted to list mail envelopes for the default account using the himalaya CLI. The command executed successfully but returned no envelopes, accompanied by several IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default -o json
- The command returned an empty list []
- IMAP warnings present regarding missing text and unsolicited HIGHESTMODSEQ status
- IMAP client reported missing required UNSEEN OK untagged response

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- envelope list

_Importance: 3 · Confidence: 1_
