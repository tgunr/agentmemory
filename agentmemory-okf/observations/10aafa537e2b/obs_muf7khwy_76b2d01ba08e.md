---
type: Error
title: Terminal command syntax error
description: Incorrect parameter usage in terminal tool call
resource: agentmemory://observation/obs_muf7khwy_76b2d01ba08e
tags: ["shell command execution", "git diff", "error"]
timestamp: 2026-09-24T07:26:26.477292+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to run shell commands using a Python-style parameter `code` in the `terminal` tool. This resulted in a tool error specifying that shell commands must be passed via the `command` parameter.

## Facts
- The tool `terminal` was called with a `code` parameter instead of a `command` parameter.
- The intended operation was to review git diffs for `tui_gateway/methods_tools.py` and the first 100 lines of `tui_gateway/server.py`.

## Concepts
- shell command execution
- git diff

## Files
- `tui_gateway/methods_tools.py`
- `tui_gateway/server.py`

_Importance: 2 · Confidence: 0.9_
