---
type: CommandRun
title: List Himalaya email envelopes
description: Checking inbox via terminal using himalaya client
resource: agentmemory://observation/obs_mtynwd9f_1a35bd313613
tags: ["CLI email client", "himalaya", "infrastructure monitoring", "CI/CD failure", "Netdata Cloud alerts", "commandrun"]
timestamp: 2026-09-12T17:31:29.178661+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_123053
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the himalaya CLI. The output reveals several unread messages, including critical infrastructure alerts from Netdata and a failed E2E test run in the hermes-agent repository.

## Facts
- Command used: himalaya envelope list --account default
- Identified multiple unread emails marked with '*'
- Critical alerts found from Netdata Cloud regarding Web log bad requests (98.9%) and successful requests (1.1%) on pve
- CI/CD failure alert: [tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)

## Concepts
- CLI email client
- himalaya
- infrastructure monitoring
- CI/CD failure
- Netdata Cloud alerts

_Importance: 3 · Confidence: 1_
