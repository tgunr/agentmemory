---
type: file_write
title: macOS disk cleanup script written to scratch
description: post_tool_call hook after write_file operation
resource: agentmemory://observation/obs_mxvqgs87_7c535a7bbe0f
tags: ["bash script", "macOS disk cleanup", "file write", "file_write"]
timestamp: 2026-12-20T10:58:51.750039+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 5
confidence: 1
---
# Summary

A bash script for safe macOS disk cleanup was written to the Hermes scratch directory. It performs read-only analysis of disk usage and safe cleanup targets, then optionally deletes contents after explicit user confirmation. The write was verified successful with no linting available for .sh files.

## Facts
- Path: /Users/davec/.hermes/profiles/desktop/cache/scratch/mac-disk-cleanup.sh
- Bytes written: 2483; directories created: true; verified: true
- Script supports two modes: analyze (read-only scan) and cleanup (confirmed deletion)
- Targets include ~/Library/Caches, ~/Library/Logs, ~/Downloads, ~/.Trash, and container caches
- Uses set -euo pipefail, confirms before deleting, deletes contents not directories, skips locked files

## Concepts
- bash script
- macOS disk cleanup
- file write

## Files
- `/Users/davec/.hermes/profiles/desktop/cache/scratch/mac-disk-cleanup.sh`

_Importance: 5 · Confidence: 1_
