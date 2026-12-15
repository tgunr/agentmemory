---
type: CommandRun
title: Explore hermes cron CLI usage and list jobs
description: Investigating cron management capabilities in hermes agent
resource: agentmemory://observation/obs_mxnlui5h_80a9450a6e8e
tags: ["cron job management", "agentic workflows", "CLI documentation", "hermes cron", "commandrun"]
timestamp: 2026-12-14T18:27:24.389071+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 4
confidence: 1
---
# Summary

The user ran help commands for `hermes cron edit` and attempted to list existing cron jobs. This provides the necessary CLI interface documentation for managing scheduled agent tasks and discovering existing job configurations.

## Facts
- The system warns that a previous `hermes update` may have left gateways in a mixed state (pre-update modules serving).
- `hermes cron edit` requires a `job_id` as a positional argument.
- `hermes cron edit` supports various flags: `--schedule`, `--prompt`, `--skill`, `--script`, `--no-agent`, `--continuity`, and `--monitor-script`.
- `--no-agent` mode allows a script to be the job itself rather than using an LLM.
- `--continuity` allows a job to see its own previous output for run-to-run context.

## Concepts
- cron job management
- agentic workflows
- CLI documentation
- hermes cron

## Files
- `~/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
