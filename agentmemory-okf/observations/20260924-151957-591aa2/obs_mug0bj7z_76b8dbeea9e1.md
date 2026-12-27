---
type: CommandRun
title: Listed contents of ~/.hermes/hermes-agent
description: Terminal command ls -la run on the Hermes agent repository root
resource: agentmemory://observation/obs_mug0bj7z_76b8dbeea9e1
tags: ["Python project structure", "Hermes agent repository", "CLI and gateway modules", "virtualenv and cache directories", "commandrun"]
timestamp: 2026-09-24T20:51:17.133260+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 2
confidence: 1
---
# Summary

The agent inspected the root of the Hermes agent project directory to understand its layout. The listing shows a substantial Python project with CLI, gateway, agent, evaluation, cron, and Docker components, though the output was truncated before the full file set could be seen.

## Facts
- The command listed the directory ~/.hermes/hermes-agent/ and the returned output is truncated after the first portion of the listing.
- The root contains large Python-oriented project areas including agent, gateway, hermes_cli, acp_adapter, apps, cron, docker, and evals.
- Top-level files include cli.py, hermes_constants.py, batch_runner.py, hermes_logging.py, hermes_state_common.py, Dockerfile, docker-compose.yml, AGENTS.md, compat_manifest.json, and COMPAT_MANIFEST.md.
- Environment and tool artifacts include .venv, .hermes-runtime, .pytest-cache, .pytest_cache, .ruff_cache, .kilo, and hermes_agent.egg-info.
- A .git entry appears as a regular file of 3 bytes rather than a directory, and .hermes-bootstrap-complete is present.

## Concepts
- Python project structure
- Hermes agent repository
- CLI and gateway modules
- virtualenv and cache directories

## Files
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/hermes_constants.py`
- `~/.hermes/hermes-agent/agent`
- `~/.hermes/hermes-agent/gateway`
- `~/.hermes/hermes-agent/Dockerfile`

_Importance: 2 · Confidence: 1_
