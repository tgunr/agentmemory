---
type: CommandRun
title: Hermes CLI serve process detected via ps
description: post_tool_call terminal inspection
resource: agentmemory://observation/obs_mt383bhd_b4be058ce739
tags: ["process monitoring", "Python virtualenv", "Hermes CLI", "ps aux", "commandrun"]
timestamp: 2026-08-21T17:28:08.158541+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 0.9
---
# Summary

A process listing confirmed the Hermes CLI agent server is currently active as PID 46922. It is launched through the project virtualenv Python with the serve subcommand. This verifies the Hermes agent service is running on the system.

## Facts
- PID 46922 is running /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main serve
- The process was found using ps aux filtered for hermes_cli.main with exit code 0

## Concepts
- process monitoring
- Python virtualenv
- Hermes CLI
- ps aux

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`

_Importance: 4 · Confidence: 0.9_
