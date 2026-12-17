---
type: CommandRun
title: Inspect .gitignore in ~/.hermes
description: Checking version control rules for the Hermes directory
resource: agentmemory://observation/obs_mt4mzwun_780382377bbb
tags: ["gitignore patterns", "allowlist pattern", "secret management", "commandrun"]
timestamp: 2026-08-22T17:13:09.643291+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 3
confidence: 1
---
# Summary

The user inspected the .gitignore file in the ~/.hermes directory to understand which files are tracked versus ignored. This clarifies the structure of the Hermes memory and skill management system.

## Facts
- The repository ignores everything by default using /*
- Explicitly tracks config.yaml, memories/, .gitignore, skills/, and scripts/
- Excludes various metadata files in skills/ like .hub/index-cache/, .usage.json, and .curator_state
- Excludes __pycache__ directories within scripts/ and skills/
- .env files are strictly ignored to prevent secret leakage

## Concepts
- gitignore patterns
- allowlist pattern
- secret management

## Files
- `~/.hermes/.gitignore`

_Importance: 3 · Confidence: 1_
