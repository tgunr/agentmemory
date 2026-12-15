---
type: CommandRun
title: List email envelopes via himalaya
description: Retrieving recent messages from the mail inbox
resource: agentmemory://observation/obs_mtehcyws_bbb90203fedf
tags: ["email client CLI", "himalaya", "envelope retrieval", "commandrun"]
timestamp: 2026-08-29T14:33:02.901987+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_093007
importance: 3
confidence: 1
---
# Summary

The system executed a himalaya command to list the latest email envelopes and processed the JSON output using a Python script. This provides visibility into the current inbox state and recent subjects for further processing.

## Facts
- Command used: himalaya envelope list
- Found 17 envelopes in the inbox
- Envelope schema: ['id', 'flags', 'subject', 'from', 'to', 'date', 'has_attachment']
- Includes a GitHub notification for [tgunr/hermes-agent] E2E failure (ID: 111924)

## Concepts
- email client CLI
- himalaya
- envelope retrieval

## Files
- `/tmp/hermes-inbox-50.json`

_Importance: 3 · Confidence: 1_
