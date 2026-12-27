---
type: FileRead
title: Read tests/cli/test_route_command.py
description: ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_ms64rtja_082ba2d42738
tags: ["subprocess.run argv safety", "shell injection prevention", "slash command dispatch", "fileread"]
timestamp: 2026-07-29T13:38:49.026828+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 4
confidence: 1
---
# Summary

Read the test file for the /route command dispatch. It verifies that /route safely invokes router.py by passing the user prompt as a real argv element via subprocess.run with shell=False, protecting against shell-quoting pitfalls from quotes, $, and backticks in prompts.

## Facts
- File path: tests/cli/test_route_command.py
- Tests HermesCLI.process_command /route slash command dispatch
- /route shells out to model-selection-routing skill's router.py
- Tests require subprocess.run to receive prompt as argv list element, not shell=True
- Test cases cover basic dispatch, prompts with quotes, and shell metacharacters ($ and backticks)
- Asserts prompt arrives verbatim as final argv element
- Asserts shell kwarg is None or False to prevent shell injection

## Concepts
- subprocess.run argv safety
- shell injection prevention
- slash command dispatch

## Files
- `tests/cli/test_route_command.py`

_Importance: 4 · Confidence: 1_
