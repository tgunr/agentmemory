---
type: CommandRun
title: kanban_show returned task t_8742a3cd details
description: post_tool_call hook output for daily orchestration task
resource: agentmemory://observation/obs_mxw1ug03_04895a10ca3a
tags: ["daily orchestration runner", "dedupe across runs", "launchd plist scheduling", "per-source error isolation", "kanban task dependencies", "commandrun"]
timestamp: 2026-12-20T16:17:24.867344+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 5
confidence: 1
---
# Summary

The kanban_show tool returned details for task t_8742a3cd, a todo item to build a daily runner that loads config, runs collectors, feeds items to a classifier, and writes dated Markdown + JSON/CSV reports. The task has three running parents and one child. Acceptance criteria require --once mode, macOS scheduling docs (launchd preferred, cron acceptable), error isolation per source, and deduplication across runs.

## Facts
- Tool: kanban_show, input task_id: t_8742a3cd, status: ok, duration_ms: 19
- Task title: "Wire daily orchestration, reporting, and scheduling", status: todo, workspace_kind: scratch
- Parents: t_2f9f127b, t_a432cdc0, t_c9a13b5c (all status: running)
- Children: t_88f1e873
- Reference conventions: local-58fd568834fde3156e22263aad067203a99c3a85e37c5b746024abdc453d8afd
- Acceptance: --once produces report, launchd/cron plist documented, per-source error isolation, no duplicate leads on rerun

## Concepts
- daily orchestration runner
- dedupe across runs
- launchd plist scheduling
- per-source error isolation
- kanban task dependencies

## Files
- `opportunity_scanner/config.py`
- `docs/CONFIG.md`
- `config.example.yaml`
- `~/.hermes/skills/integrations/amazon-access`

_Importance: 5 · Confidence: 1_
