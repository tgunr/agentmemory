---
type: CommandRun
title: uv sync --extra dev fails: dev extra not defined
description: Project workdir /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_mwz9scy9_ab42670b75bd
tags: ["uv package manager", "Python optional-dependencies table", "pyproject.toml configuration", "uv.lock file", "commandrun"]
timestamp: 2026-11-27T17:43:20.721320+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

The agent deleted uv.lock and attempted `uv sync --extra dev` in the imgtagplus project. Dependency resolution succeeded (123 packages), but uv rejected the `--extra dev` flag because no `dev` extra is declared in the project's optional-dependencies table, likely in pyproject.toml.

## Facts
- Removed uv.lock successfully (rm exit: 0)
- uv sync resolved 123 packages in 289ms
- Command failed: Extra `dev` is not defined in the optional-dependencies table for imgtagplus
- Exit code was 0 with no shell error; failure is a uv project configuration error
- Task ID: 20261005_021022_78c10e

## Concepts
- uv package manager
- Python optional-dependencies table
- pyproject.toml configuration
- uv.lock file

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/pyproject.toml`
- `/Users/davec/Desktop/DXF/imgtagplus/uv.lock`

_Importance: 5 · Confidence: 1_
