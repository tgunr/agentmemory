---
type: Search
title: Ruff usage across code-health tooling
description: Searched scripts/check and scripts/code_health for ruff references
resource: agentmemory://observation/obs_mwhvn6t3_3be71d468a9f
tags: ["ruff linter", "code health ratchet", "pinned ruff version", "search"]
timestamp: 2026-11-15T13:35:19.759301+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 5
confidence: 1
---
# Summary

Grep results show ruff is deeply integrated into the Hermes agent's code-health system: it runs as a named check job, is resolved via a pinned ruff runner, is wired into the CLI for measurement and version reporting, and is referenced in health config rules. This establishes ruff as the pinned Python linter for the repo.

## Facts
- Ruff is a workflow guard registered in scripts/check alongside "health"
- scripts/check imports resolve_ruff from scripts.code_health.ruff_runner
- scripts/code_health/cli.py uses pinned_version and resolve_ruff for ruff execution and version printing
- scripts/code_health/config.py defines ruff-related health rules including C901 cyclomatic complexity and noqa handling

## Concepts
- ruff linter
- code health ratchet
- pinned ruff version

## Files
- `scripts/check`
- `scripts/code_health/cli.py`
- `scripts/code_health/config.py`
- `scripts/code_health/ruff_runner.py`

_Importance: 5 · Confidence: 1_
