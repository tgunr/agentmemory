---
type: file_edit
title: Add --port CLI flag entry to CHANGELOG
description: imgtagplus CHANGELOG.md unreleased section
resource: agentmemory://observation/obs_muoogzw1_c3bb680ef1f8
tags: ["CHANGELOG maintenance", "CLI flag and environment variable configuration", "file_edit"]
timestamp: 2026-09-30T22:29:32.206067+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 4
confidence: 1
---
# Summary

A patch inserted a changelog entry documenting the new `--port` CLI flag and `IMGTAGPLUS_PORT` environment variable for the Web UI server, noting that startup, health checks, and the interactive menu URL respect the configured port.

## Facts
- Added `--port` CLI flag and `IMGTAGPLUS_PORT` env var for Web UI server
- Startup/health checks and interactive menu URL follow configured port
- File modified: /Users/davec/Desktop/DXF/imgtagplus/CHANGELOG.md
- Lint skipped: no linter for .md files
- Patch succeeded; diff applied under ## [Unreleased] ### Added

## Concepts
- CHANGELOG maintenance
- CLI flag and environment variable configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/CHANGELOG.md`

_Importance: 4 · Confidence: 1_
