---
type: CommandRun
title: List test files and check untracked files in imgtagplus-fork
description: Repository at /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muq1ut69_cb37352c8af9
tags: ["Python test suite", "git untracked files", "project structure", "commandrun"]
timestamp: 2026-10-01T21:31:57.870845+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 2
confidence: 1
---
# Summary

The command enumerated the tests/ directory of the imgtagplus-fork repository and checked for untracked files. The test suite covers CLI, converter, scanner, VLM, server modules (browse, images, tagging), metadata, profiler, app runtime, and tagger cache. No untracked files exist in the git working tree.

## Facts
- tests/ directory contains conftest.py, fixtures/, __pycache__, and 13 test files including test_cli.py, test_converter.py, test_scanner.py, test_vlm.py, test_server_browse.py, test_server_images.py, test_server_tagging.py
- Additional test files: test_app_runtime.py, test_metadata.py, test_profiler.py, test_tagger_cache.py
- git status --short | grep "^??" returned exit code 1, indicating no untracked files in the working tree

## Concepts
- Python test suite
- git untracked files
- project structure

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/`

_Importance: 2 · Confidence: 1_
