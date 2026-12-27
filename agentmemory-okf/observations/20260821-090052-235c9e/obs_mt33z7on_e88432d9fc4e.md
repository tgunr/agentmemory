---
type: CommandRun
title: Found running Hermes CLI serve process
description: Checked for active hermes_cli.main processes
resource: agentmemory://observation/obs_mt33z7on_e88432d9fc4e
tags: ["Hermes CLI", "process monitoring", "commandrun"]
timestamp: 2026-08-21T15:32:58.146192+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 0.9
---
# Summary

The command located one active Hermes CLI serve process. It identifies the PID and command path so the running agent service can be monitored or managed.

## Facts
- PID 10274 is running /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main serve
- Reported CPU usage is 7.5%

## Concepts
- Hermes CLI
- process monitoring

_Importance: 2 · Confidence: 0.9_
