---
type: CommandRun
title: List Himalaya email envelopes
description: Checking recent emails via himalaya CLI
resource: agentmemory://observation/obs_mtynwlgo_c74ad05d9fad
tags: ["CLI email client", "CI/CD failure notification", "himalaya", "commandrun"]
timestamp: 2026-09-12T17:31:39.810500+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_123053
importance: 4
confidence: 1
---
# Summary

The user listed the first page of email envelopes using the himalaya CLI. The list contains various notifications, including a critical E2E test failure for the hermes-agent repository.

## Facts
- Command used: himalaya envelope list --account default --page-size 5 --page 1
- Retrieved 5 recent envelopes with IDs ranging from 112198 to 112202
- Envelope 112198 contains a failure notification: [tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)

## Concepts
- CLI email client
- CI/CD failure notification
- himalaya

_Importance: 4 · Confidence: 1_
