---
type: CommandRun
title: List email envelopes via himalaya
description: Using himalaya CLI to fetch recent messages
resource: agentmemory://observation/obs_mtynxgtq_8cee4e6b6f31
tags: ["email client CLI", "system monitoring alerts", "CI/CD failure notifications", "himalaya", "commandrun"]
timestamp: 2026-09-12T17:32:20.456626+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_123053
importance: 2
confidence: 1
---
# Summary

The user listed the most recent 20 email envelopes using the himalaya CLI. The output reveals several automated system alerts regarding Netdata monitoring and CI/CD failures for hermes-agent.

## Facts
- Command executed: himalaya envelope list --account default --page-size 20
- Recent critical messages include Netdata Cloud alerts (Web log bad requests/success rates, System memory utilization) and hermes-agent E2E run failures.
- Alerts are categorized by ID, flags, subject, from, and date.

## Concepts
- email client CLI
- system monitoring alerts
- CI/CD failure notifications
- himalaya

_Importance: 2 · Confidence: 1_
