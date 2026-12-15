---
type: CommandRun
title: List Himalaya Envelopes
description: Attempted to list top 20 envelopes for the default account
resource: agentmemory://observation/obs_mts6aaol_5b847f89b8a5
tags: ["Himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-09-08T04:31:48.880655+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_233056
importance: 2
confidence: 0.9
---
# Summary

The user attempted to list the first 20 envelopes using the Himalaya CLI. The command executed successfully but returned no data, suggesting the default account contains no envelopes or the list is empty.

## Facts
- Command executed: himalaya envelope list --account default --all
- The command returned an empty output with exit code 0

## Concepts
- Himalaya CLI
- envelope management

_Importance: 2 · Confidence: 0.9_
