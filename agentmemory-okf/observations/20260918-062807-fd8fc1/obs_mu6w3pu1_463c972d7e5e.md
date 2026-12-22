---
type: FileRead
title: Read command dispatch methods in methods_tools.py
description: Lines 480-539 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py (file truncated at 539 of 1490 lines)
resource: agentmemory://observation/obs_mu6w3pu1_463c972d7e5e
tags: ["command dispatch", "quick command execution", "session-scoped HERMES_HOME", "Python subprocess shell=True", "fileread"]
timestamp: 2026-09-18T11:43:18.406093+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 4
confidence: 1
---
# Summary

Read the middle section of tui_gateway/methods_tools.py showing command dispatch logic including quick command execution, plugin command handlers, and session-scoped HERMES_HOME binding. The code reveals security-relevant patterns: shell execution with environment API keys, output redaction, and profile-home scoping to fix an issue where unscoped calls resolved against the launch profile (#110695).

## Facts
- File contains _dispatch_quick function handling quick commands of type "exec" via subprocess.run(shell=True) with sanitized env and output redaction
- _session_home_scope context manager binds HERMES_HOME to session's profile_home via hermes_constants override/reset
- _is_profile_skill_command checks if /base is a skill command within scoped session home
- Quick command output capped at 4000 chars and passed through agent.redact.redact_sensitive_text
- Line 527 contains a redacted secret ([REDACTED_SECRET](profile_home))
- Modules referenced: hermes_cli.commands, tools.environments.local, agent.redact, hermes_cli.plugins, hermes_constants, agent.skill_commands

## Concepts
- command dispatch
- quick command execution
- session-scoped HERMES_HOME
- Python subprocess shell=True

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
