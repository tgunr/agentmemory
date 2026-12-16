---
type: CommandRun
title: List Himalaya Envelopes
description: Querying email/envelope list via Himalaya CLI
resource: agentmemory://observation/obs_mtyyo4ug_9f4089e17382
tags: ["CLI email client", "himalaya", "CI/CD failure", "system monitoring", "commandrun"]
timestamp: 2026-09-12T22:33:00.804351+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_173033
importance: 3
confidence: 1
---
# Summary

The user retrieved a list of recent envelopes using the Himalaya CLI. The list contains critical information regarding an E2E test failure for 'hermes-agent' and system resource warnings on the 'pve' host.

## Facts
- Command executed: himalaya envelope list --account default
- Output contains various subjects including CI/CD failures, system alerts, and OpenAI billing notifications
- One significant entry: [tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)
- System alerts indicate high memory utilization (79.9% and 90.1%) on 'pve'

## Concepts
- CLI email client
- himalaya
- CI/CD failure
- system monitoring

_Importance: 3 · Confidence: 1_
