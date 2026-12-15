---
type: CommandRun
title: List IMAP email envelopes
description: Using himalaya CLI to retrieve recent email headers
resource: agentmemory://observation/obs_mtwhnihl_6ca1139095bb
tags: ["IMAP protocol", "email envelope", "CLI", "himalaya", "commandrun"]
timestamp: 2026-09-11T05:01:06.001108+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_000037
importance: 2
confidence: 1
---
# Summary

The user executed the himalaya CLI to list the latest 50 email envelopes from the default account. The output provides a summary of recent email subjects, senders, and dates, though some IMAP protocol warnings were logged during the process.

## Facts
- Command executed: himalaya envelope list --account default -s 50
- Received IMAP warnings regarding missing text in imap_codec and unsolicited HIGHESTMODSEQ status
- Recent emails include discussions on [factor/factor] PR #3210 and [tgunr/hermes-agent] failures

## Concepts
- IMAP protocol
- email envelope
- CLI
- himalaya

_Importance: 2 · Confidence: 1_
