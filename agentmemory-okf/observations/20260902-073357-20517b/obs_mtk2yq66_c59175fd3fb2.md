---
type: Search
title: Search for TERMINAL_CWD in hermes-agent repo
description: File-only search across /Users/davec/.hermes/hermes-agent for the TERMINAL_CWD symbol
resource: agentmemory://observation/obs_mtk2yq66_c59175fd3fb2
tags: ["TERMINAL_CWD", "terminal working directory", "cron scheduling", "gateway runtime", "environment variables documentation", "search"]
timestamp: 2026-09-02T12:36:40.828057+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 3
confidence: 1
---
# Summary

A repository-wide file-only search for TERMINAL_CWD returned 20 matching files across execution tools, gateway code, cron jobs, tests, and documentation. The result indicates TERMINAL_CWD is referenced in multiple components related to terminal working-directory handling and cron/task environments. This helps locate where terminal cwd behavior is defined, passed, or tested.

## Facts
- Search pattern: TERMINAL_CWD; path: /Users/davec/.hermes/hermes-agent; limit: 20; output_mode: files_only
- total_count was 20, so results may be truncated by the limit
- Matches include tools/code_execution_tool.py, tools/file_tools.py, tools/terminal_tool.py, tools/environments/local.py, tools/delegate_tool.py, and tools/mcp_tool.py
- Matches include gateway/runtime_footer.py, gateway/cwd_placeholder.py, gateway/slash_commands.py, gateway/platforms/base.py, and gateway/run.py
- Matches include cron/scheduler.py, cron/jobs.py, and cron tests: tests/cron/test_terminal_cwd_lock.py, tests/cron/test_cron_workdir.py, tests/cron/test_cron_failure_summarizer_inactivity.py
- Other matches: evals/readtool/runner.py, tests/test_tui_gateway_server.py, and environment variable docs at website/docs/reference/environment-variables.md plus its zh-Hans translation

## Concepts
- TERMINAL_CWD
- terminal working directory
- cron scheduling
- gateway runtime
- environment variables documentation

## Files
- `/Users/davec/.hermes/hermes-agent/tools/code_execution_tool.py`
- `/Users/davec/.hermes/hermes-agent/evals/readtool/runner.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/cron/jobs.py`
- `/Users/davec/.hermes/hermes-agent/tools/file_tools.py`
- `/Users/davec/.hermes/hermes-agent/tools/delegate_tool.py`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_tool.py`
- `/Users/davec/.hermes/hermes-agent/tools/environments/local.py`
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool.py`
- `/Users/davec/.hermes/hermes-agent/gateway/runtime_footer.py`
- `/Users/davec/.hermes/hermes-agent/gateway/cwd_placeholder.py`
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands.py`
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/base.py`
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_terminal_cwd_lock.py`
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_cron_workdir.py`
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_cron_failure_summarizer_inactivity.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/tests/test_tui_gateway_server.py`
- `/Users/davec/.hermes/hermes-agent/website/docs/reference/environment-variables.md`
- `/Users/davec/.hermes/hermes-agent/website/i18n/zh-Hans/docusaurus-plugin-content-docs/current/reference/environment-variables.md`

_Importance: 3 · Confidence: 1_
