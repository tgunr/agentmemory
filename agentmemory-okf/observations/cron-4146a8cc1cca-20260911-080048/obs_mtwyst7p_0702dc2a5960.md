---
type: CommandRun
title: List Himalaya email envelopes
description: Retrieving recent emails using himalaya CLI
resource: agentmemory://observation/obs_mtwyst7p_0702dc2a5960
tags: ["email client CLI", "IMAP protocol", "himalaya", "CI/CD notifications", "commandrun"]
timestamp: 2026-09-11T13:01:06.656477+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_080048
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes via the himalaya CLI for the current date. This provides context on recent notifications, specifically build failures in tgunr repositories.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- Found email ID 112177 regarding [tgunr/warp] Run failed at startup
- Found email ID 112176 regarding [tgunr/hermes-agent] Run failed
- IMAP warnings observed regarding missing text and UNSEEN responses

## Concepts
- email client CLI
- IMAP protocol
- himalaya
- CI/CD notifications

## Files
- `none`

_Importance: 3 · Confidence: 1_
