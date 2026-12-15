---
type: file_write
title: Document pytest import failure in new repos
description: Added troubleshooting notes for ModuleNotFoundError during pytest collection
resource: agentmemory://observation/obs_mske23v1_076a3c835c1a
tags: ["pytest collection failure", "ModuleNotFoundError", "Python package discovery", "PYTHONPATH", "file_write"]
timestamp: 2026-08-08T13:07:31.978260+00:00
source: agentmemory
session_id: 20260808_075315_ed73a0
importance: 4
confidence: 1
---
# Summary

A troubleshooting guide was created to document a specific edge case where pytest fails to discover subpackages in a newly scaffolded repository. This information helps prevent time loss during future environment setups where import machinery issues arise.

## Facts
- pytest collection fails with ModuleNotFoundError even when __init__.py files exist
- python3 -m pytest succeeds in running but collection fails
- pkgutil.iter_modules() only detects top-level modules, missing submodules
- Setting PYTHONPATH to repo root does not resolve the issue

## Concepts
- pytest collection failure
- ModuleNotFoundError
- Python package discovery
- PYTHONPATH

## Files
- `references/new-repo-pytest-collection-failure.md`

_Importance: 4 · Confidence: 1_
