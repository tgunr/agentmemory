---
type: CommandRun
title: List recent email envelopes
description: Using himalaya CLI to retrieve latest email messages
resource: agentmemory://observation/obs_mtv5gktj_e1ac71dd0d46
tags: ["email CLI", "CI/CD failure notification", "hermes-agent", "E2E testing", "commandrun"]
timestamp: 2026-09-10T06:32:00.861187+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_013030
importance: 4
confidence: 1
---
# Summary

The user listed the last 5 email envelopes using the himalaya CLI. A critical failure notification regarding the hermes-agent E2E tests was identified in the inbox.

## Facts
- Command used: himalaya envelope list --account default -s 5
- Email ID 112150 is a failure notification: [tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)
- Email sender for the failure report is Dave Carlton

## Concepts
- email CLI
- CI/CD failure notification
- hermes-agent
- E2E testing

_Importance: 4 · Confidence: 1_
