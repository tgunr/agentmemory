---
type: Error
title: Terminal tool rejected code parameter, requires command
description: post_tool_call hook, terminal tool usage error
resource: agentmemory://observation/obs_muo1xxts_64f3b9cd528f
tags: ["terminal tool parameter validation", "execute_code vs terminal", "YAML config inspection", "error"]
timestamp: 2026-09-30T11:58:51.518824+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 2
confidence: 1
---
# Summary

A terminal tool invocation failed because the Python code was passed in the code parameter, which the terminal tool does not accept. The tool expects a shell command string in command; Python snippets should go to execute_code. The intended work was to inspect the moa configuration in a Hermes config file.

## Facts
- Tool called was terminal with a code parameter containing Python/YAML code
- Error: terminal requires a shell command in command parameter, not code
- Suggested fix: use execute_code(code=...) for Python, or terminal(command=...) for shell
- Intended action: read moa block and auxiliary keys from /Users/davec/.hermes/config.yaml

## Concepts
- terminal tool parameter validation
- execute_code vs terminal
- YAML config inspection

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
