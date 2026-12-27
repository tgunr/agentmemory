---
type: file_edit
title: Remove sandbox and file system access CLI arguments from Web UI
description: Patched imgtagplus/cli.py to delete --ffsa, --sandbox, and --sandbox-dir arguments
resource: agentmemory://observation/obs_mupupjbg_9d38e2c7e268
tags: ["CLI argument parsing", "Web UI file system access", "argparse", "sandbox mode configuration", "file_edit"]
timestamp: 2026-10-01T18:11:54.503580+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 6
confidence: 1
---
# Summary

A patch removed three Web UI-related CLI arguments from imgtagplus/cli.py: --full-file-system-access (--ffsa), --sandbox, and --sandbox-dir. These arguments controlled file picker sandbox behavior for the Web UI server. The modification was successful and passed linting.

## Facts
- Removed --full-file-system-access / --ffsa argument from CLI argument parser
- Removed --sandbox argument with default=True from CLI argument parser
- Removed --sandbox-dir argument with type=Path and default=None from CLI argument parser
- Changes applied to /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- Patch succeeded with lint status ok

## Concepts
- CLI argument parsing
- Web UI file system access
- argparse
- sandbox mode configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 6 · Confidence: 1_
