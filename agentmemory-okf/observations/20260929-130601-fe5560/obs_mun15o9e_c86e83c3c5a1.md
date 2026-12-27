---
type: FileRead
title: Extracted stream delta and bang command code from Hermes agent files
description: Ran sed/grep via execute_code to inspect bang_shell.py, events.py, prompt_voice.py, and prompt_turn.py
resource: agentmemory://observation/obs_mun15o9e_c86e83c3c5a1
tags: ["streaming delta handling", "bang shell command execution", "message.delta event", "PromptSubmitStatus enum", "环境清理与子进程执行", "fileread"]
timestamp: 2026-09-29T18:49:06.573086+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The agent extracted and inspected source code from four Hermes agent files to understand streaming delta handling and shell command execution. Key findings include the run_bang_command function that runs user-typed shell commands with a filtered environment, the StreamDeltaPayload/message.delta event for streaming assistant replies, the PromptSubmitStatus enum states, and the delta buffering/emission logic in prompt_turn.py that also feeds TTS. This matters for understanding how streamed assistant text and command execution are wired together in the system.

## Facts
- bang_shell.py lines 89-141 define _bang_env() and run_bang_command(command, cwd, timeout, writer) which executes shell commands with a sanitized environment via build_subprocess_env()
- run_bang_command streams merged stdout/stderr through a writer callback, handles timeout (exit 124) and KeyboardInterrupt (exit 130), and uses shell=True intentionally
- events.py defines StreamDeltaPayload at line 110 and emits "message.delta" event at line 120 with text and optional rendered fields
- prompt_voice.py defines PromptSubmitStatus WireEnum at line 54 with values: streaming, queued, steered, redirected
- prompt_turn.py lines 690-705 show delta holding logic, _append_inflight_delta, _emit("message.delta", sid, payload), and TTS queue integration
- A SyntaxWarning was raised about invalid escape sequence "|" in the grep pattern

## Concepts
- streaming delta handling
- bang shell command execution
- message.delta event
- PromptSubmitStatus enum
- 环境清理与子进程执行

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 4 · Confidence: 1_
