---
type: CommandRun
title: Inspected cli.py quick-command exec branch and file mtimes
description: Checked committed CLI quick-command implementation and edited file timestamps
resource: agentmemory://observation/obs_mt4ioecp_ad354e3c4462
tags: ["CLI quick commands", "Python subprocess.run", "shell=True", "environment sanitization", "credential leakage prevention", "Windows console suppression", "file mtimes", "commandrun"]
timestamp: 2026-08-22T15:12:13.989934+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the committed cli.py quick-command exec branch and checked timestamps of edited files. The committed implementation executes configured quick commands via a sanitized subprocess environment and includes Windows console suppression. The command completed successfully, with cli.py and tui_gateway/methods_tools.py edited around 08:03 and gateway/run.py later at 09:29.

## Facts
- The command ran in ~/.hermes/hermes-agent and exited 0.
- git show HEAD:cli.py lines 12330-12350 show quick_commands lookup via self.config.get("quick_commands", {}), matching base_cmd.lstrip("/"), and an exec branch when qcmd.get("type") == "exec".
- The exec branch runs exec_cmd with subprocess.run(shell=True, capture_output=True, text=True, encoding="utf-8", errors="replace", timeout=30, env=sanitized_env).
- It builds sanitized_env with tools.environments.local.build_subprocess_env(); comments say shell=True is intentional for user-defined quick_commands config snippets, not agent/LLM-controlled, and env sanitization prevents credential leakage because the CLI process has API keys in os.environ.
- It imports windows_hide_flags from hermes_cli._subprocess_compat to suppress Windows console flash, citing issue #56747.
- Mtimes: cli.py Aug 22 08:03:26 2026; gateway/run.py Aug 22 09:29:39 2026; tui_gateway/methods_tools.py Aug 22 08:03:41 2026.

## Concepts
- CLI quick commands
- Python subprocess.run
- shell=True
- environment sanitization
- credential leakage prevention
- Windows console suppression
- file mtimes

## Files
- `cli.py`
- `gateway/run.py`
- `tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
