---
type: CommandRun
title: PopClip Extension kanban task retrieved
description: kanban_show for task t_025d5325 showing PopClip→Hermes integration task
resource: agentmemory://observation/obs_mxuccxt0_1cb53af64637
tags: ["kanban task decomposition", "PopClip extension", "Hermes API integration", "API server auth and deployment", "commandrun"]
timestamp: 2026-12-19T11:36:11.556992+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 4
confidence: 1
---
# Summary

The kanban_show tool returned full details for task t_025d5325, a PopClip extension project to send selection or clipboard content to Hermes as chat. The task is decomposed into five subtasks, three of which remain pending, and the integration document outlines the Hermes API contract including auth, endpoints, retry rules, clipboard fallback semantics, and the requirement to enable the disabled local API server before the extension can function.

## Facts
- Task t_025d5325 "PopClip Extension" is in todo status, assignee default, priority 0, workspace scratch
- Task body: build a PopClip extension to send current selection or clipboard to Hermes as chat content
- Task has 5 parent tasks; 3 unsatisfied: t_73196033 (todo), t_910c8483 (running), t_cfb53eb2 (todo); root wakes when all children complete
- Hermes ingest API server at 127.0.0.1:8642 with Bearer API_SERVER_KEY auth; default action is fire-and-forget POST /v1/runs (202, Idempotency-Key, optional X-Hermes-Session-Key)
- Synchronous /v1/chat/completions is the ask mode; session endpoints continue conversations; API server currently disabled on this host
- Integration document at popclip-hermes/INTEGRATION.md; artifact at /home/davec/.hermes/kanban/attachments/t_1d79f8ff/INTEGRATION.md
- Enabling API server via API_SERVER_ENABLED/API_SERVER_KEY is a documented deployment step, not an assumption

## Concepts
- kanban task decomposition
- PopClip extension
- Hermes API integration
- API server auth and deployment

## Files
- `popclip-hermes/INTEGRATION.md`
- `/home/davec/.hermes/kanban/attachments/t_1d79f8ff/INTEGRATION.md`

_Importance: 4 · Confidence: 1_
