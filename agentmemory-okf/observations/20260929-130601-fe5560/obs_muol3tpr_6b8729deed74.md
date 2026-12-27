---
type: CommandRun
title: Git diff reveals new bang shell mode feature
description: post_tool_call hook inspecting uncommitted changes in hermes-agent repo
resource: agentmemory://observation/obs_muol3tpr_6b8729deed74
tags: ["bang shell mode", "PromptSubmitResult contract", "hermes_cli/bang_shell", "!command prefix", "commandrun"]
timestamp: 2026-09-30T20:55:18.829493+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 6
confidence: 1
---
# Summary

The agent inspected a git diff showing a new "bang shell mode" feature being added to the Hermes gateway. Users can prefix submissions with `!` to run a shell command in the session cwd, with output streamed through normal message frames so all clients render it unchanged. The `bang` and `bang_exit` fields were added to PromptSubmitResult across TypeScript, OpenRPC JSON, and Python contracts, preserving the CLI invariant of zero tokens and untouched prompt cache.

## Facts
- Ran `git diff` on four files in /Users/davec/.hermes/hermes-agent via execute_code
- Added `bang?: boolean | null` and `bang_exit?: number | null` to PromptSubmitResult in gateway-contract.generated.ts and gateway-contract.openrpc.json
- Added same `bang: bool | None` and `bang_exit: int | None` fields to PromptSubmitResult in tui_gateway/contracts/prompt_voice.py with docstring explaining bang shell mode
- tui_gateway/methods_prompt.py gained `import os`, `_BANG_EXEC_TIMEOUT = 120` (matches hermes_cli.bang_shell.DEFAULT_TIMEOUT), `_bang_command()` parser for leading `!`, and `_run_bang_turn()` implementation
- Bang mode streams shell command output through message.start → deltas → message.complete frames; model is never invoked and agent transcript is not touched

## Concepts
- bang shell mode
- PromptSubmitResult contract
- hermes_cli/bang_shell
- !command prefix

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py`
- `/Users/davec/.hermes/hermes-agent/apps/shared/src/gateway-contract.generated.ts`
- `/Users/davec/.hermes/hermes-agent/apps/shared/src/gateway-contract.openrpc.json`

_Importance: 6 · Confidence: 1_
