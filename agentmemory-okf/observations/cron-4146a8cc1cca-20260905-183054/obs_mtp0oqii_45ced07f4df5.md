---
type: CommandRun
title: List Himalaya Envelopes
description: Querying envelope list for 2026-09-05
resource: agentmemory://observation/obs_mtp0oqii_45ced07f4df5
tags: ["himalaya cli", "shell piping", "envelope management", "commandrun"]
timestamp: 2026-09-05T23:31:46.358816+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_183054
importance: 2
confidence: 1
---
# Summary

The user executed a complex shell pipeline to list and format Himalaya envelopes for a specific date. The output provides a tab-separated list of envelope IDs, subjects, senders, and timestamps.

## Facts
- Retrieved 9 envelopes for the date 2026-09-05
- Envelopes include notifications from tgunr/hermes-agent, rsync.net, Vevor, Quora, Link, cst-dev, and Atlassian
- Commands used: himalaya envelope list, tail, sed, and awk for parsing

## Concepts
- himalaya cli
- shell piping
- envelope management

_Importance: 2 · Confidence: 1_
