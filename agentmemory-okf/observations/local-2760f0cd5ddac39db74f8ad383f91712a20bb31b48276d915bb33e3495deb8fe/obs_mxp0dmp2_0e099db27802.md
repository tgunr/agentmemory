---
type: CommandRun
title: Terminal command failed: himalaya envelope view
description: Attempted to view a himalaya envelope via CLI
resource: agentmemory://observation/obs_mxp0dmp2_0e099db27802
tags: ["CLI subcommand error", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T18:01:57.542575+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 2
confidence: 1
---
# Summary

The user attempted to use the 'view' subcommand with the himalaya CLI, but the command failed because 'view' is not a valid subcommand for 'envelope'. The tool output suggests checking '--help' for correct usage.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope view --account default 368925
- Exit code: 2
- Error message: unrecognized subcommand 'view'

## Concepts
- CLI subcommand error
- himalaya CLI

_Importance: 2 · Confidence: 1_
