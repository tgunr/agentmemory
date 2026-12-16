---
type: CommandRun
title: List email envelopes via himalaya
description: Querying email metadata for 2026-09-10
resource: agentmemory://observation/obs_mtvptohk_a26777fed125
tags: ["email client CLI", "himalaya", "envelope list", "commandrun"]
timestamp: 2026-09-10T16:02:04.443164+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_110050
importance: 2
confidence: 1
---
# Summary

The user executed a command to inspect the email inbox metadata for a specific date. This provides a high-level overview of recent incoming communications and their subjects.

## Facts
- Used `himalaya` CLI to list envelopes for the 'default' account.
- Filtered and formatted output using a Python one-liner to show ID, date, sender, and subject.
- Retrieved 11 envelopes from 2026-09-10.
- Envelopes include notifications from GitHub, Apple ID security alerts, and Quora digests.

## Concepts
- email client CLI
- himalaya
- envelope list

## Files
- `none`

_Importance: 2 · Confidence: 1_
