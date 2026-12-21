---
type: FileRead
title: Read Hermes config.yaml lines 785-844
description: /Users/davec/.hermes/config.yaml, truncated at line 844 of 1186
resource: agentmemory://observation/obs_mtkd2glc_78bd7920f8f9
tags: ["YAML configuration", "Hermes config", "security settings", "kanban orchestrator", "code execution", "tool search", "cron chronos", "fileread"]
timestamp: 2026-09-02T17:19:31.197183+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 3
confidence: 1
---
# Summary

Read lines 785-844 of /Users/davec/.hermes/config.yaml, capturing provider lists, enabled plugins, security, cron/chronos, kanban, code execution, tool search, and logging settings. The file is 1186 lines total and was truncated, requiring a follow-up read at offset 845.

## Facts
- Providers listed: teams-platform, teams_pipeline, xai, xai-provider, xiaomi-provider, zai-provider
- Enabled plugins include agentmemory_observer, browser/browser_use, custom-provider, dashboard_auth/nous, disk-cleanup, image_gen/fal, kilocode-provider
- hooks_auto_accept: false
- Security: redact_secrets true, tirith_enabled true, tirith_timeout 5, tirith_fail_open true, allow_private_urls false, allow_lazy_installs true
- Cron chronos portal_url: https://portal.nousresearch.com, wrap_response true
- Kanban: dispatch_in_gateway true, failure_limit 2, auto_decompose true, auto_decompose_per_tick 3, dispatch_stale_timeout_seconds 14400
- Code execution: mode project, max_tool_calls 50, timeout 300
- Tool search: enabled auto, threshold_pct 10, search_default_limit 5, max_search_limit 20
- Logging: level INFO, max_size_mb 5
- File has 1186 total lines; next read offset is 845

## Concepts
- YAML configuration
- Hermes config
- security settings
- kanban orchestrator
- code execution
- tool search
- cron chronos

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
