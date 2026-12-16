---
type: CommandRun
title: List Himalaya email envelopes
description: Checking recent email messages via terminal
resource: agentmemory://observation/obs_mtuvsue6_7e460b1074e3
tags: ["email client", "himalaya", "CLI email management", "commandrun"]
timestamp: 2026-09-10T02:01:36.974906+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_210045
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the first 20 email envelopes in the default Himalaya account. This provides visibility into recent communications, including a potential alert regarding a failed E2E run for hermes-agent.

## Facts
- Command used: himalaya envelope list --account default
- Found email ID 112150 regarding "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"
- Found email ID 112142 regarding "Recovered, Web log successful = 51.5%, on pve" from Netdata Cloud

## Concepts
- email client
- himalaya
- CLI email management

_Importance: 2 · Confidence: 1_
