---
type: CommandRun
title: himalaya envelope list fails on unknown 'after' argument
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxzq4jrb_464b7b401a43
tags: ["CLI command execution", "himalaya email client", "argument parsing error", "commandrun"]
timestamp: 2026-12-23T06:00:25.607785+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 2
confidence: 1
---
# Summary

A terminal command was run to list Gmail envelopes using himalaya with a date filter after 2026-12-21. The command failed because himalaya's envelope list subcommand does not accept the positional 'after' argument, producing a usage error. Despite the command failure, the hook reported status ok and the shell exit code was 0.

## Facts
- Executed command: /opt/homebrew/bin/himalaya envelope list --account gmail -s 100 after 2026-12-21 2>&1 | head -80
- Tool output error: unexpected argument 'after' found
- Command exit code was 0; hook status ok; duration 171 ms
- himalaya envelope list does not accept a positional 'after' date argument

## Concepts
- CLI command execution
- himalaya email client
- argument parsing error

_Importance: 2 · Confidence: 1_
