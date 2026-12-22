---
type: FileRead
title: Read Hermes CLI quick command exec handling
description: Lines 12535+ of cli.py show user-defined shell quick commands
resource: agentmemory://observation/obs_mt9yniao_6505a8083dee
tags: ["quick_commands", "CLI command dispatch", "subprocess shell execution", "environment sanitization", "placeholder argument substitution", "shlex quoting", "Windows subprocess flags", "output redaction", "fileread"]
timestamp: 2026-08-26T10:38:17.181914+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 2
confidence: 1
---
# Summary

The read exposed the Hermes CLI quick-command execution path. It shows user-defined exec commands are run directly in a subprocess without an LLM call, with placeholder argument expansion and a sanitized environment. The excerpt is truncated near output redaction, but it documents security-sensitive subprocess behavior.

## Facts
- Read /Users/davec/.hermes/hermes-agent/cli.py with offset 12535 and limit 90; the excerpt covers CLI quick command dispatch and execution.
- User-defined quick commands bypass the agent loop and make no LLM call when the base command matches quick_commands in config.
- For quick_commands entries with type "exec", the code runs the command with subprocess.run using shell=True, capture_output=True, text=True, encoding utf-8, errors replace, timeout 30, and a sanitized environment from tools.environments.local.build_subprocess_env.
- Comments state shell=True is intentional because quick commands are user-defined shell snippets from config.yaml, not agent or LLM controlled, and the environment is sanitized to prevent API key and credential leakage.
- Argument substitution treats $1 as the whole prompt as one argument and $@ as each word as a separate argument; it handles quoted forms "$1", "$@", '$1', and '$@' as well as bare forms using shlex.quote and shlex.split.
- Output uses result.stdout.strip() or result.stderr.strip(); the code begins passing output to agent.redact redaction, but the tool output is truncated before the full redaction call.
- The subprocess call uses windows_hide_flags from hermes_cli._subprocess_compat to avoid console flashing on Windows, referencing issue #56747.

## Concepts
- quick_commands
- CLI command dispatch
- subprocess shell execution
- environment sanitization
- placeholder argument substitution
- shlex quoting
- Windows subprocess flags
- output redaction

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 2 · Confidence: 1_
