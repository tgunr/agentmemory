---
type: task
title: Kanban task t_8742a3cd: daily orchestration runner details
description: post_tool_call hook returned kanban_show for task t_8742a3cd
resource: agentmemory://observation/obs_mxw1uryy_7fd5d819faee
tags: ["kanban task", "daily orchestration runner", "launchd scheduling", "dedupe across runs", "per-source error isolation", "task dependencies", "task"]
timestamp: 2026-12-20T16:17:40.378974+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

The kanban_show tool returned full details for task t_8742a3cd, a todo item to create a daily orchestration runner. The task is blocked by three running parent tasks. Its acceptance criteria define a --once command, macOS scheduling via launchd or cron, error isolation between sources, and idempotent reruns without duplicate leads.

## Facts
- Task ID t_8742a3cd, title "Wire daily orchestration, reporting, and scheduling", status todo, assignee default, workspace scratch (unresolved)
- Parents t_2f9f127b, t_a432cdc0, t_c9a13b5c all status running (unsatisfied); child t_88f1e873
- Task body requires building a daily runner: load config, run enabled collectors, feed classifier, write dated Markdown + JSON/CSV reports, dedupe across runs, per-source error isolation, run summary, retention/cleanup
- Acceptance: --once command produces report; launchd/cron plist documented; failed source does not stop others; rerun does not duplicate leads
- Reference convention hash: local-58fd568834fde3156e22263aad067203a99c3a85e37c5b746024abdc453d8afd
- Recent related work: t_5539956c (opportunity_scanner/config.py schema, docs/CONFIG.md, config.example.yaml) and t_792c9df4 (amazon-access skill)

## Concepts
- kanban task
- daily orchestration runner
- launchd scheduling
- dedupe across runs
- per-source error isolation
- task dependencies

## Files
- `opportunity_scanner/config.py`
- `docs/CONFIG.md`
- `config.example.yaml`

_Importance: 5 · Confidence: 1_
