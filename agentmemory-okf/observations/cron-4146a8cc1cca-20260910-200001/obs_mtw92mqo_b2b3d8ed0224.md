---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email account via himalaya CLI
resource: agentmemory://observation/obs_mtw92mqo_b2b3d8ed0224
tags: ["IMAP protocol", "CLI email client", "himalaya", "JSON output", "commandrun"]
timestamp: 2026-09-11T01:00:54.809594+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_200001
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list the most recent email envelopes using the himalaya CLI. The command returned a JSON list of recent emails and some IMAP protocol warnings during the connection process.

## Facts
- Command used: himalaya envelope list --account default -o json -s 5
- Retrieved last 5 email envelopes in JSON format
- IMAP warnings observed regarding missing text and unsolicited HIGHESTMODSEQ response
- Email subjects include: "The Daily Ground Sep 10th", "ChatGPT (Codex) Desktop support", "[tgunr/hermes-agent] Run failed...", "New in Kilo...", and "Up To 30% Off Home Refresh"

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- JSON output

_Importance: 2 · Confidence: 1_
