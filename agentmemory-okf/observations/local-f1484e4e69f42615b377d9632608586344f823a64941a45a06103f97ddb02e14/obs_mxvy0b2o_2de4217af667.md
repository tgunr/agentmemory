---
type: Observation
title: Compared PVE and Mini session JSON files; found 42 PVE-only sessions
description: Python execution analyzing /tmp/pve_sessions.json against /tmp/mini_sessions.json
resource: agentmemory://observation/obs_mxvy0b2o_2de4217af667
tags: ["session data reconciliation", "JSON session files", "Python data analysis", "project path attribution", "observation"]
timestamp: 2026-12-20T14:29:59.951335+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

A Python execution compared two local session datasets by ID and reported 42 sessions present only in the PVE data. The sessions cluster under two Hermes project paths and span the previous day through the current analysis time, which is useful for reconciling or auditing session coverage.

## Facts
- Script loaded /tmp/pve_sessions.json and /tmp/mini_sessions.json and computed PVE sessions whose IDs are absent from Mini sessions.
- Found 42 PVE-only sessions.
- Most common project prefixes: /home/davec/.hermes (25) and /home/davec/.hermes/kanban/workspaces/t_ (17).
- PVE-only session startedAt range is 2026-12-19T07:41:03.114Z through 2026-12-20T14:01:11.323Z.
- Latest six PVE-only sessions: local-0a68087f74d12f1eb888e5849c0b0f at 2026-12-20T01:58:34.701Z with 22 observations; local-b6b4c9c4a5124a053bbe7f6e6300f0 at 2026-12-20T09:01:42.778Z with 2; local-00c06599f5a0ef2e3cf07aceb210b3 at 2026-12-20T09:06:15.390Z with 11; local-1daa25a953025b15d6ad1876dbe882 at 2026-12-20T09:19:27.695Z with 12; local-33fd2759a336633eccf449a9ee8a20 at 2026-12-20T12:01:12.222Z with 1; local-19021336c020271dc787788ff646e9 at 2026-12-20T14:01:11.323Z with 4.

## Concepts
- session data reconciliation
- JSON session files
- Python data analysis
- project path attribution

## Files
- `/tmp/pve_sessions.json`
- `/tmp/mini_sessions.json`

_Importance: 4 · Confidence: 1_
