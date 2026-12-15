---
type: CommandRun
title: List Himalaya Envelopes
description: Retrieving email/notification envelopes for the current date
resource: agentmemory://observation/obs_mtyxiz78_129fafebde5a
tags: ["CLI email client", "system monitoring", "memory utilization", "CI/CD failure", "commandrun"]
timestamp: 2026-09-12T22:01:00.590027+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_170028
importance: 3
confidence: 1
---
# Summary

The user queried the Himalaya CLI to list recent envelopes. The output shows several system alerts, specifically regarding high memory usage on a Proxmox/PVE host and CI/CD failures for the hermes-agent.

## Facts
- Command executed: himalaya envelope list --account default date "$TODAY"
- Recent notifications include E2E test failures ([tgunr/hermes-agent]), Netdata system memory warnings (79.9% and 90.1% utilization), and OpenAI account updates
- High memory utilization detected on 'pve' host

## Concepts
- CLI email client
- system monitoring
- memory utilization
- CI/CD failure

_Importance: 3 · Confidence: 1_
