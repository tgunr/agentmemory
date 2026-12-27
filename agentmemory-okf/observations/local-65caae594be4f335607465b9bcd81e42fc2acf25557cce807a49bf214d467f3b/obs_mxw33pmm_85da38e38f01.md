---
type: FileRead
title: Read opportunity-scanner pyproject.toml
description: Project metadata and packaging configuration
resource: agentmemory://observation/obs_mxw33pmm_85da38e38f01
tags: ["Python packaging", "setuptools", "package data", "fileread"]
timestamp: 2026-12-20T16:52:36.862718+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 2
confidence: 1
---
# Summary

The pyproject.toml defines a setuptools-based Python package named opportunity-scanner. It specifies Python 3.10+, PyYAML as the only dependency, a CLI entry point, and prompt template files under the package's prompts directory.

## Facts
- Project name is opportunity-scanner, version 0.2.0
- Requires Python >=3.10
- Runtime dependency is PyYAML>=6.0
- Console script entry point is opportunity-scanner = opportunity_scanner.cli:main
- Setuptools package data includes opportunity_scanner/prompts/*/*.txt and *.md

## Concepts
- Python packaging
- setuptools
- package data

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/pyproject.toml`

_Importance: 2 · Confidence: 1_
