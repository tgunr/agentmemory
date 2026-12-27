---
type: CommandRun
title: Added /shell CLI command for direct shell execution
description: Git commit cab55c2b83 in hermes-agent repository
resource: agentmemory://observation/obs_muf7a7ub_1d34e7c1efd4
tags: ["CLI command registration", "subprocess shell execution", "/shell command", "CLI-only commands", "commandrun"]
timestamp: 2026-09-24T07:18:26.862243+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 6
confidence: 1
---
# Summary

A git show command revealed commit cab55c2b83 which added a /shell command to the Hermes CLI. The command executes arbitrary shell commands directly via Python subprocess with shell=True, has a 30-second timeout, and is registered as CLI-only. This is significant because it allows direct system command execution from the CLI with potential security implications.

## Facts
- Commit cab55c2b8311c71530901164d421fdc9c6a95881 by Dave Carlton, dated 2026-06-15
- Added /shell command to cli.py (33 lines) and hermes_cli/commands.py (2 lines)
- /shell <command> runs subprocess.run with shell=True, 30s timeout, captures stdout/stderr
- CLI-only command, bypasses LLM involvement, stdin set to DEVNULL
- Registered in COMMAND_REGISTRY as cli_only=True with args_hint="<command>"
- Errors and timeouts caught and displayed via rich console output

## Concepts
- CLI command registration
- subprocess shell execution
- /shell command
- CLI-only commands

## Files
- `cli.py`
- `hermes_cli/commands.py`

_Importance: 6 · Confidence: 1_
