---
type: CommandRun
title: Shell execution and !cmd handling in tui_gateway
description: Grep of ~/.hermes/hermes-agent/tui_gateway for bang, shell and !cmd
resource: agentmemory://observation/obs_mufdjz6t_903dcef5ecaa
tags: ["shell.exec", "!cmd inline substitution", "subprocess.run with shell=True", "approval safety module", "TUI gateway", "MCP discovery daemon thread", "smart approvals", "timeout and error codes", "commandrun"]
timestamp: 2026-09-24T10:13:59.904915+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

The grep located the gateway shell execution path: shell.exec is exposed in contracts and implemented in methods_tools.py, using subprocess with shell=True so the user-facing !cmd grammar such as pipes, redirects and interpolation works. Related code shows safety and approval guards, timeouts and error codes, plus shell usage in setup probes, MCP discovery and session reaping. This is useful for tracing how !cmd commands are authorized and executed.

## Facts
- Search targeted bang, shell and !cmd in tui_gateway Python files and found shell execution paths across gateway methods and contracts.
- tui_gateway/contracts/tools_commands.py:152-167 defines a shell.exec/cli.exec section using ShellExecParams and ShellExecResult; its documentation says shell.exec runs a safe non-dangerous shell command captured for !cmd or inline substitution.
- tui_gateway/methods_tools.py:1730 registers @method("shell.exec"); line 1755 notes that shell=True preserves the user-facing !cmd grammar including pipes, redirects and interpolation; line 1759 uses a 30s timeout and fail_code 5003; line 1744 returns error 5001 when the approval safety module is not importable.
- tui_gateway/methods_tools.py:202-206 wraps subprocess.run(cmd, cwd=os.getcwd(), shell=shell, env=env, **_capture_run_kwargs(timeout)); line 565 calls subprocess.run(exec_cmd, shell=True, env=env, **_capture_run_kwargs(120)).
- tui_gateway/server.py:174 includes shell.exec in a method list alongside session.resume, session.workspace.move, skills.manage and slash.exec; line 2472 imports agent.shell_hooks.register_from_config; line 2465 states MCP discovery runs in a daemon thread so a dead server cannot freeze the shell.
- tui_gateway/methods_config.py:250 defines a shared shell for setup.status and setup.runtime_check with probe(profile, scoped); line 280 notes that an after-boot change such as the Models page, a picker key or hermes setup from a shell flips it.
- tui_gateway/methods_complete.py:170 references commands guard-flagged as "shell command via -c/-lc flag" under smart approvals.
- tui_gateway/session_reaper.py:48 shells out to the operator's secret command with a 30s CLI budget and a process-global lock; line 106 discusses budget overrun caused by a slow state.db write or a scope binding that shells out.
- tui_gateway/hosted_room_service.py:133 says marker-less dirs such as cron or log side-effect shells are not profiles.
- tui_gateway/methods_projects.py:133 notes host path spelling differences; remote shells hand back Linux paths and promoting one mints something related to paths.

## Concepts
- shell.exec
- !cmd inline substitution
- subprocess.run with shell=True
- approval safety module
- TUI gateway
- MCP discovery daemon thread
- smart approvals
- timeout and error codes

## Files
- `tui_gateway/contracts/tools_commands.py`
- `tui_gateway/methods_tools.py`
- `tui_gateway/server.py`
- `tui_gateway/methods_config.py`
- `tui_gateway/methods_complete.py`
- `tui_gateway/session_reaper.py`
- `tui_gateway/hosted_room_service.py`
- `tui_gateway/methods_projects.py`

_Importance: 3 · Confidence: 1_
