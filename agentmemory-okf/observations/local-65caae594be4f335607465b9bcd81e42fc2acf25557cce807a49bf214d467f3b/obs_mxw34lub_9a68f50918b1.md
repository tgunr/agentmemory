---
type: file_write
title: Created pyproject.toml for opportunity-scanner package
description: Project metadata and packaging config at base/pyproject.toml
resource: agentmemory://observation/obs_mxw34lub_9a68f50918b1
tags: ["Python packaging", "setuptools", "pyproject.toml", "file_write"]
timestamp: 2026-12-20T16:53:18.611066+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

Wrote a new pyproject.toml defining the opportunity-scanner package metadata, dependencies, entry points, and package data. This establishes the project's packaging and CLI commands for the kanban workspace.

## Facts
- Project name: opportunity-scanner, version 0.3.0
- Requires Python >=3.10, dependency PyYAML>=6.0
- Build backend: setuptools.build_meta with setuptools>=68
- Console scripts: opportunity-scanner (cli:main), opportunity-collect (cli:collect_main), opportunity-run (runner:run_main)
- Package includes opportunity_scanner with prompt data files (prompts/*/*.txt, prompts/*/*.md)

## Concepts
- Python packaging
- setuptools
- pyproject.toml

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/pyproject.toml`

_Importance: 5 · Confidence: 1_
