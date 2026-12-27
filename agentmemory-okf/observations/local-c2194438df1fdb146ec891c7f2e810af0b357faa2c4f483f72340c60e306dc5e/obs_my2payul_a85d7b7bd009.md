---
type: CommandRun
title: himalaya envelope list fails with unexpected argument Junk
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_my2payul_a85d7b7bd009
tags: ["himalaya CLI", "command-line argument error", "commandrun"]
timestamp: 2026-12-25T08:00:44.013420+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes in the Junk folder using the himalaya CLI, but failed because envelope list does not accept a positional folder argument. The application returned a usage error, though the surrounding shell pipeline reported exit code 0. This indicates a command syntax mistake rather than a system failure.

## Facts
- Executed command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 15 Junk 2>&1 | tail -20
- himalaya error: unexpected argument 'Junk' found; usage is himalaya envelope list [OPTIONS]
- Command duration was 271ms, tool status ok, is_error false
- Shell pipeline exit code reported as 0 despite himalaya usage error

## Concepts
- himalaya CLI
- command-line argument error

_Importance: 4 · Confidence: 1_
