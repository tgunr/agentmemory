---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Checking recent messages and system alerts in the default account
resource: agentmemory://observation/obs_mtxtw8o3_664b8475ad2c
tags: ["CLI email client", "E2E test failure", "System monitoring alerts", "himalaya", "commandrun"]
timestamp: 2026-09-12T03:31:34.724009+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_223047
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya CLI. The output reveals recent notifications including a failed E2E test run for hermes-agent and system resource warnings from Netdata Cloud.

## Facts
- Command used: himalaya envelope list
- Recent high-priority subject: "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"
- System alerts detected: Netdata Cloud reported high memory utilization (90.3% and 79.6%) on pve
- Email ID 112189 is from Dave Carlton regarding a failed E2E run

## Concepts
- CLI email client
- E2E test failure
- System monitoring alerts
- himalaya

_Importance: 3 · Confidence: 1_
