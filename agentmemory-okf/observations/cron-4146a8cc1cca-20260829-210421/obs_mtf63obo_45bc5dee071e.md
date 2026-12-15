---
type: CommandRun
title: List recent Himalaya envelopes
description: Executing himalaya CLI to retrieve account envelopes
resource: agentmemory://observation/obs_mtf63obo_45bc5dee071e
tags: ["CLI tool", "envelope management", "himalaya", "commandrun"]
timestamp: 2026-08-30T02:05:39.680576+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_210421
importance: 2
confidence: 1
---
# Summary

The user ran a terminal command to list the most recent envelopes from the default Himalaya account. This provides a snapshot of recent communication or notification entries in the system.

## Facts
- Command used: himalaya envelope list --account default --page-size 5
- Retrieved 5 recent envelopes with IDs ranging from 111926 to 111930
- Includes unread/starred items (marked with *) like "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"

## Concepts
- CLI tool
- envelope management
- himalaya

_Importance: 2 · Confidence: 1_
