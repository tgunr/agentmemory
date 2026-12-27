---
type: FileRead
title: Read quick command and plugin dispatch logic in methods_tools.py
description: Lines 491-525 of 1490 in /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mu6wzykv_84f5c629eb52
tags: ["quick command dispatch", "subprocess execution with sanitized env", "HERMES_HOME session scoping", "plugin command handlers", "fileread"]
timestamp: 2026-09-18T12:08:22.729743+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

Read a slice of methods_tools.py revealing how quick commands and plugin commands are dispatched in the TUI gateway, including the session-scoped HERMES_HOME binding introduced to fix launch-profile resolution (#110695). The exec path runs shell commands with a sanitized environment and redacts secrets from output.

## Facts
- _dispatch_quick (line 491) resolves quick commands by name from config, supporting type "exec" (subprocess run with shell=True, 30s timeout, 4000-char output cap, sensitive text redaction) and type "alias" (returns target)
- _plugin_command_handler (line 507) retrieves handlers from hermes_cli.plugins; _run_plugin_command (line 514) invokes and stringifies the result
- _session_home_scope (line 518) is a context manager binding HERMES_HOME to the session's profile so skill/bundle/quick-command resolution is home-keyed
- Comment references issue #110695: unscoped calls resolve against the launch profile
- Exec path builds subprocess env via tools.environments.local.build_subprocess_env and redacts output via agent.redact.redact_sensitive_text

## Concepts
- quick command dispatch
- subprocess execution with sanitized env
- HERMES_HOME session scoping
- plugin command handlers

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
