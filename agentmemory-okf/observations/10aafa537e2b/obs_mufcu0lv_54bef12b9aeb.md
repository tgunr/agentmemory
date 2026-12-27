---
type: Search
title: HERMES session platform environment variable usage
description: Grep search for HERMES_DESKTOP, HERMES_WEBUI, HERMES_TUI, HERMES_SESSION_PLATFORM in Python source
resource: agentmemory://observation/obs_mufcu0lv_54bef12b9aeb
tags: ["HERMES_SESSION_PLATFORM", "environment variable", "ContextVar", "session platform detection", "search"]
timestamp: 2026-09-24T09:53:48.688729+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A grep search mapped where HERMES session platform environment variables are consumed across the Hermes agent codebase. HERMES_SESSION_PLATFORM acts as a ContextVar identifying the session origin (cli, api_server, buzz, yuanbao, etc.) and controls platform-specific behavior for skills, cron jobs, async delegation, and approvals. HERMES_DESKTOP_* variables are set during desktop CLI boot in main_desktop.py.

## Facts
- Command searched ~/.hermes/hermes-agent for HERMES_DESKTOP, HERMES_WEBUI, HERMES_TUI, HERMES_SESSION_PLATFORM across .py files, excluding tests
- HERMES_SESSION_PLATFORM is read via get_session_env() or _session_env() in 20+ files including gateway config/client, tts_tool, cronjob_job_args, local_env_policy, async_delegation, skills_tool, mcp_tool, terminal_tool_background, approval_context, kanban_tools, send_message_tool
- Platform values observed: "buzz", "api_server", "yuanbao", "cli"; used to gate cron delivery, skill availability, async delegation, and webhook approvals
- HERMES_DESKTOP_* variables (BOOT_FAKE, IGNORE_EXISTING, HERMES_ROOT, CWD, DISABLE_GPU, PASSWORD_STORE, DEV_SERVER) are configured in hermes_cli/main_desktop.py during desktop boot
- HERMES_SESSION_PLATFORM is described as a concurrency-safe ContextVar in local_env_policy.py

## Concepts
- HERMES_SESSION_PLATFORM
- environment variable
- ContextVar
- session platform detection

## Files
- `./tools/connectors/gateway/config.py`
- `./tools/connectors/gateway/client.py`
- `./tools/tts_tool.py`
- `./tools/cronjob_job_args.py`
- `./tools/environments/local_env_policy.py`
- `./tools/async_delegation.py`
- `./tools/skills_tool_setup.py`
- `./tools/skills_tool.py`
- `./tools/mcp_tool.py`
- `./tools/terminal_tool_background.py`
- `./tools/approval_context.py`
- `./tools/kanban_tools.py`
- `./tools/send_message_tool.py`
- `./hermes_cli/main_desktop.py`
- `./hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
