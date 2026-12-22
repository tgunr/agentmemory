---
type: CommandRun
title: Projects stats command executed
description: Ran projects.py stats to list project registry summary
resource: agentmemory://observation/obs_mtd65ui3_ef28baa7f8c9
tags: ["project registry", "CLI stats command", "productivity tracking", "commandrun"]
timestamp: 2026-08-28T16:31:48.647558+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 2
confidence: 1
---
# Summary

Executed the projects stats command to inspect the productivity project registry. The registry contains 6 active projects across 5 categories, with uv-printing being the largest category at 2 projects. This is a routine read operation providing an overview of tracked projects.

## Facts
- Command: python3 ~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py stats
- Total projects: 6, all with status "active"
- Project registry location: /Users/davec/.hermes/profiles/cc/projects.yaml
- Category breakdown: uv-printing (2), plaque (1), software (1), printer-maintenance (1), uv (1)
- Exit code: 0, no errors

## Concepts
- project registry
- CLI stats command
- productivity tracking

## Files
- `/Users/davec/.hermes/profiles/cc/projects.yaml`
- `~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 2 · Confidence: 1_
