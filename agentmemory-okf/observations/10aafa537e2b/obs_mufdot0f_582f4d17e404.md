---
type: FileRead
title: Read bang_shell.py helper functions
description: Inspected security and environment helpers in the CLI bang shell module.
resource: agentmemory://observation/obs_mufdot0f_582f4d17e404
tags: ["bang shell", "terminal approval guards", "subprocess environment filtering", "CLI session restrictions", "fileread"]
timestamp: 2026-09-24T10:17:45.177575+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

The read exposed helper functions that gate and sandbox bang-shell execution for interactive CLI use. They prevent gateway, cron, and platform sessions from gaining a shell, reuse terminal approval guards, and filter secrets from the subprocess environment. This matters because user-typed bang commands otherwise risk remote execution or secret leakage if these checks are weakened.

## Facts
- Read /Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py lines 41-100; the file has 141 lines total and the read was truncated at line 100.
- bang_shell_enabled() returns True only for interactive local CLI sessions; it disables bang commands when HERMES_GATEWAY_SESSION, HERMES_CRON_SESSION, or a non-empty HERMES_SESSION_PLATFORM is set, with a fallback env parser accepting 1/true/yes/on.
- resolve_bang_cwd() mirrors the terminal tool's working-directory order by calling get_session_cwd(session_key), then falling back to _get_env_config().get("cwd"), and returns None on import or resolution errors.
- check_bang_approval() delegates to tools.terminal_tool._check_all_guards(command, "local", has_host_access=False), reusing hardline blocklist, user deny rules, tirith findings, and dangerous-command prompts; it returns approved True only when the gate cannot be imported.
- _bang_env() builds the subprocess environment via tools.environments.local.build_subprocess_env() to filter Hermes-managed secrets before running user-typed commands.
- run_bang_command() begins at line 100 with parameters command, cwd, timeout=DEFAULT_TIMEOUT, and writer, but its body was not read.

## Concepts
- bang shell
- terminal approval guards
- subprocess environment filtering
- CLI session restrictions

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 3 · Confidence: 1_
