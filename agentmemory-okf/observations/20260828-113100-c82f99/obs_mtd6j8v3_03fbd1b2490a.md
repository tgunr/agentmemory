---
type: CommandRun
title: Created "Texas 3 Color" project under epoxy
description: Ran projects.py create with resin/epoxy tag and specified workspace path
resource: agentmemory://observation/obs_mtd6j8v3_03fbd1b2490a
tags: ["project scaffolding CLI", "workspace path normalization", "epoxy/resin project tracking", "commandrun"]
timestamp: 2026-08-28T16:42:13.789575+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 3
confidence: 1
---
# Summary

A CLI project-creation command was run to scaffold a new resin/epoxy project named "Texas 3 Color" under the parent epoxy project. The tool succeeded and created the workspace, but it normalized the requested path into a lowercase hyphenated directory name, which is worth noting for future file operations or links.

## Facts
- Command: python3 ~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py create "Texas 3 Color" -d "Texas 3 Color project" -c resin -t epoxy --parent epoxy --path "/Volumes/projects/epoxy/Texas 3 Color"
- Exit code 0, no errors; output reported "created project: Texas 3 Color (under 'epoxy')"
- Actual workspace path returned was /Volumes/projects/epoxy/texas-3-color (normalized to lowercase hyphenated form), differing from the --path input with spaces and capitalization
- Project metadata: category resin, tag epoxy, parent project epoxy, description "Texas 3 Color project"

## Concepts
- project scaffolding CLI
- workspace path normalization
- epoxy/resin project tracking

## Files
- `~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`
- `/Volumes/projects/epoxy/texas-3-color`

_Importance: 3 · Confidence: 1_
