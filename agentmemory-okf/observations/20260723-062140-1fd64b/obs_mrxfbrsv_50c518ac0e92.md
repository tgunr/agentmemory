---
type: CommandRun
title: Search for functionMetrics in viewer index.html
description: Inspecting dashboard data structures in the web viewer
resource: agentmemory://observation/obs_mrxfbrsv_50c518ac0e92
tags: ["dashboard data schema", "HTML template generation", "client-side metrics rendering", "commandrun"]
timestamp: 2026-07-23T11:24:20.477221+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

The user ran a grep command to inspect how `functionMetrics` is used within the dashboard's HTML generation logic. This helps understand the data schema expected by the frontend viewer.

## Facts
- The variable `fMetrics` is populated from `h.functionMetrics` or defaults to an empty array.
- The dashboard rendering logic handles `healthStatus`, `activeSessions`, `nodeCount`, and `edgeCount`.
- The viewer includes a "First run" hero section if `d.sessions.length` is 0.
- The UI provides instructions to run `npx @agentmemory/agentmemory demo` to seed data.

## Concepts
- dashboard data schema
- HTML template generation
- client-side metrics rendering

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_
