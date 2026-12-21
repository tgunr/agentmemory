---
type: CommandRun
title: Add --source filter to session consolidation script
description: Python one-liner patches write_okf_sessions.py to filter by frontmatter source
resource: agentmemory://observation/obs_mti6r5vx_4831e1a40ddf
tags: ["argparse CLI argument", "frontmatter filtering", "document ingestion pipeline", "commandrun"]
timestamp: 2026-09-01T04:47:14.057399+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 5
confidence: 1
---
# Summary

A terminal command used Python to patch the session consolidation script, adding a --source CLI argument that filters imported documents by their frontmatter source field. The change skips any document whose type is not Conversation or whose source doesn't match the provided argument, incrementing the skipped_type counter. The patch was applied successfully with no errors.

## Facts
- Modified file: /Users/davec/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py
- Added --source argparse argument with default=None and help text
- Added filter to skip documents where fm.get("source") != args.source, incrementing skipped_type counter
- Exit code: 0, output: "patched source filter"

## Concepts
- argparse CLI argument
- frontmatter filtering
- document ingestion pipeline

## Files
- `/Users/davec/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py`

_Importance: 5 · Confidence: 1_
