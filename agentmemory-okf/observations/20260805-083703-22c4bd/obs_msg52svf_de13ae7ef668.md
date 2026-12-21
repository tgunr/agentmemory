---
type: CommandRun
title: Search sidebar/rail tab labels in Hermes desktop assets
description: Ran grep on /tmp/hermes-asar-extract/dist/assets/*.js to enumerate rail tab labels
resource: agentmemory://observation/obs_msg52svf_de13ae7ef668
tags: ["sidebar navigation", "rail tabs", "ASAR extraction", "desktop app reverse engineering", "commandrun"]
timestamp: 2026-08-05T13:45:02.929777+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 5
confidence: 1
---
# Summary

Ran grep searches against extracted Hermes desktop app JavaScript assets to enumerate sidebar/rail navigation tab labels. The results show workspace, sessions, cron, tasks, kanban, artifacts, and todos as candidate tab labels, with workspace being most frequent. A follow-up pattern search for quoted enum-style labels found only one match for "workspace", suggesting tab labels may be constructed dynamically or obfuscated rather than appearing as string literals.

## Facts
- Searched /tmp/hermes-asar-extract/dist/assets/*.js for sidebar/rail tab labels (Tasks, Todos, Cron, Workspace, Sessions, Kanban, Artifacts)
- Label occurrence counts: workspace 296, sessions 226, cron 211, Sessions 138, tasks 98, Cron 83, Workspace 81, kanban 64, artifacts 49, Tasks 44
- Additional counts: SessionS 34, artifacts 25, todos 20, Kanban 16, sessionS 12, croN 12, todoS 10, CRON 4, WORKSPACE 2, KANBAN 2
- Rail tab enum pattern search for quoted labels returned only 1 match: "\"workspace\""
- Command exited with code 0; no errors

## Concepts
- sidebar navigation
- rail tabs
- ASAR extraction
- desktop app reverse engineering

## Files
- `/tmp/hermes-asar-extract/dist/assets/*.js`

_Importance: 5 · Confidence: 1_
