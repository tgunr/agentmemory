---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Querying recent messages using the himalaya mail client
resource: agentmemory://observation/obs_mtzbgnjk_d207d17607cd
tags: ["CLI email client", "himalaya", "email automation", "CI/CD notifications", "commandrun"]
timestamp: 2026-09-13T04:31:06.796964+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_233026
importance: 2
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes in JSON format. This provides context on recent communications, including a notification regarding a failed GitHub Action run for hermes-agent.

## Facts
- Command used: himalaya envelope list --account default -o json
- Retrieved 5 recent email envelopes
- One email (ID 112210) is flagged as 'Seen' and relates to a failed E2E run in tgunr/hermes-agent
- Recipients include mildeal@polymicro.net and davec@polymicro.net

## Concepts
- CLI email client
- himalaya
- email automation
- CI/CD notifications

## Files
- `tgunr/hermes-agent`

_Importance: 2 · Confidence: 1_
