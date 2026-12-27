---
type: FileRead
title: Inspected bang shell, prompt sanitizer, and turn lifecycle source
description: Read key implementation details from hermes-agent source files
resource: agentmemory://observation/obs_mun2uo0c_00b606cc07ad
tags: ["bang shell execution", "prompt sanitization", "bracketed paste", "turn lifecycle", "fileread"]
timestamp: 2026-09-29T19:36:32.258902+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

This inspection captured the implementation of manual shell command execution, user prompt normalization, and the end-of-turn lifecycle. These details clarify how terminal output is streamed separately from history and how turn cleanup and state publishing are handled.

## Facts
- run_bang_command in hermes_cli/bang_shell.py executes commands with shell=True and merged stdout/stderr.
- It expands and validates cwd, streams output through a writer, and returns the process exit code; output is not inserted into history.
- sanitize_user_prompt_text in hermes_cli/input_sanitize.py strips leaked bracketed paste wrappers and collapses repeated input artifacts.
- prompt_turn.py invokes the agent, absorbs the turn result, emits message.complete, handles goal follow-up, and publishes the session control snapshot after completion.
- The turn finally block finishes the turn, resets runtime session and transport state, clears interim assistant callback, and marks the session inactive.

## Concepts
- bang shell execution
- prompt sanitization
- bracketed paste
- turn lifecycle

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/input_sanitize.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 5 · Confidence: 1_
