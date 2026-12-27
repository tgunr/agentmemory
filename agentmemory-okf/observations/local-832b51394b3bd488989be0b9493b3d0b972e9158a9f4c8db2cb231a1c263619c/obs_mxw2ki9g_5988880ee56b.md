---
type: task
title: Kanban task t_8742a3cd: Wire daily orchestration, reporting, and scheduling
description: kanban_show returned task details; parent t_2f9f127b still running, blocking start
resource: agentmemory://observation/obs_mxw2ki9g_5988880ee56b
tags: ["Kanban task orchestration", "daily runner / launchd / cron scheduling", "collector-classifier pipeline with dedupe and error isolation", "タスク管理・カンバンボード", "task"]
timestamp: 2026-12-20T16:37:40.852512+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

The kanban_show hook returned full details for task t_8742a3cd, which wires up daily orchestration, reporting, and scheduling. The task is queued as todo but blocked because parent task t_2f9f127b is still running. Another parent, t_a432cdc0, completed recently and delivered a generic web/RSS collector with canonical-URL dedupe and per-source error isolation that this task will build on.

## Facts
- Tool kanban_show called for task_id t_8742a3cd; status ok, duration 21ms
- Task status: todo, assignee: default, workspace_kind: scratch
- Parents: t_2f9f127b (running), t_a432cdc0 (completed ~1m ago), t_c9a13b5c; child: t_88f1e873
- Unsatisfied parent: t_2f9f127b (status running), so task cannot start yet
- Task body: build daily runner loading config, running enabled collectors, feeding classifier, writing dated Markdown + JSON/CSV reports; needs dedupe, per-source error isolation, run summary, retention/cleanup
- Acceptance: --once flag produces report; launchd (preferred) or cron plist documented; failed source doesn't stop others; rerun doesn't duplicate leads
- Reference convention hash: local-58fd568834fde3156e22263aad067203a99c3a85e37c5b746024abdc453d8afd

## Concepts
- Kanban task orchestration
- daily runner / launchd / cron scheduling
- collector-classifier pipeline with dedupe and error isolation
- タスク管理・カンバンボード

## Files
- `local-58fd568834fde3156e22263aad067203a99c3a85e37c5b746024abdc453d8afd`

_Importance: 5 · Confidence: 1_
