---
type: CommandRun
title: Himalaya CLI command failed with invalid -o argument
description: Terminal command returned exit code 2 due to unexpected argument
resource: agentmemory://observation/obs_mxxcee67_a318a7069cbc
tags: ["CLI argument parsing", "himalaya email client", "exit code", "commandrun"]
timestamp: 2026-12-21T14:00:37.951101+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 3
confidence: 1
---
# Summary

A terminal command using the himalaya email client failed because the -o json flag was placed before the subcommand and is not recognized in that position. The process exited with code 2 after 205ms, indicating a CLI argument parsing error rather than a network or authentication failure.

## Facts
- Command executed: himalaya -o json envelope list -a gmail -s 20 after 2026-12-18
- Error message: unexpected argument '-o' found
- Exit code: 2, status: error, is_error: true
- Duration: 205ms
- Tool name: terminal

## Concepts
- CLI argument parsing
- himalaya email client
- exit code

_Importance: 3 · Confidence: 1_
