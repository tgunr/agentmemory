---
type: CommandRun
title: Pip installation failure: resolution-too-deep
description: Attempting to install basic-pitch in virtual environment
resource: agentmemory://observation/obs_mtnc3ke7_d83f40f26404
tags: ["dependency resolution", "pip error resolution-too-deep", "dependency constraints", "commandrun"]
timestamp: 2026-09-04T19:15:41.690974+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

The attempt to install the 'basic-pitch' library failed because the dependency tree is too deep for pip's resolver. This requires manual intervention to constrain dependencies or simplify the environment.

## Facts
- Command: /tmp/bp-venv/bin/pip install basic-pitch
- Error: resolution-too-deep
- The dependency graph for basic-pitch is too complex for the current pip resolver to solve.
- Pip attempted to iterate through numerous versions of the 'narwhals' dependency.

## Concepts
- dependency resolution
- pip error resolution-too-deep
- dependency constraints

## Files
- `/tmp/bp-venv/bin/pip`

_Importance: 5 · Confidence: 1_
