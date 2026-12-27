---
type: Search
title: Kanban dispatcher references across Hermes agent codebase
description: Search results for kanban_dispatcher|start_kanban_dispatch|kanban.dispatch patterns
resource: agentmemory://observation/obs_muqjgngs_f83afd9db145
tags: ["Kanban dispatcher", "gateway embedded dispatcher", "kanban.dispatch_in_gateway config", "分派器", "文件搜索", "search"]
timestamp: 2026-10-02T05:44:50.377744+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

A file search returned 40 matches for kanban dispatcher patterns across the Hermes agent repository, revealing the embedded dispatcher lifecycle in gateway/kanban_watchers.py, configuration via kanban.dispatch_in_gateway and HERMES_KANBAN_DISPATCH_IN_GATEWAY, a standalone systemd service option, and test coverage for lock ownership in tests/gateway/test_kanban_notifier.py. This matters because it maps all touchpoints for the Kanban dispatcher component, useful for understanding how task dispatching runs inside versus outside the gateway.

## Facts
- 40 total matches found across multiple files
- Core implementation in gateway/kanban_watchers.py with _kanban_dispatcher_boot(), _kanban_dispatcher_watcher(), and lock management methods
- Config key kanban.dispatch_in_gateway defaults to true; env override HERMES_KANBAN_DISPATCH_IN_GATEWAY accepts 0/false/no/off to disable embedded dispatcher
- kanban.dispatch_stale_timeout_seconds default is 4 hours, referenced in agent/prompt_builder.py line 283
- Standalone systemd service exists at plugins/kanban/systemd/hermes-kanban-dispatcher.service
- Tests in tests/gateway/test_kanban_notifier.py manipulate _kanban_dispatcher_lock_handle for lock contention scenarios

## Concepts
- Kanban dispatcher
- gateway embedded dispatcher
- kanban.dispatch_in_gateway config
- 分派器
- 文件搜索

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers.py`
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_dispatcher.py`
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_notifier.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_startup.py`
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`
- `/Users/davec/.hermes/hermes-agent/plugins/kanban/systemd/hermes-kanban-dispatcher.service`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_kanban_notifier.py`
- `/Users/davec/.hermes/hermes-agent/website/docs/reference/environment-variables.md`
- `/Users/davec/.hermes/hermes-agent/website/i18n/zh-Hans/docusaurus-plugin-content-docs/current/reference/environment-variables.md`

_Importance: 5 · Confidence: 1_
