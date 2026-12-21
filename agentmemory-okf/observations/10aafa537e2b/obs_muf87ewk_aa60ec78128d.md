---
type: CommandRun
title: Git commit adds /shell command for direct shell execution
description: Repository: /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muf87ewk_aa60ec78128d
tags: ["CLI command registration", "subprocess shell execution", "git commit inspection", "commandrun"]
timestamp: 2026-09-24T07:44:15.662785+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A terminal git show command inspected commit cab55c2b83, revealing the addition of a /shell CLI command that executes shell commands directly via Python subprocess. The change touches cli.py (command handler) and hermes_cli/commands.py (command registry). This matters because it introduces arbitrary shell execution capability to the Hermes CLI with a 30-second timeout.

## Facts
- Commit cab55c2b8311c71530901164d421fdc9c6a95881 by Dave Carlton on Jun 15 2026
- cli.py: new shell branch executes command via subprocess.run(shell=True, timeout=30s, stdin=DEVNULL)
- hermes_cli/commands.py: registered CommandDef shell, Execute a shell command directly (CLI only), Tools & Skills, cli_only=True, args_hint=<command>
- Feature is CLI-only with no LLM involvement; prints output or error to console

## Concepts
- CLI command registration
- subprocess shell execution
- git commit inspection

## Files
- `cli.py`
- `hermes_cli/commands.py`

_Importance: 5 · Confidence: 1_
