---
type: FileRead
title: Read SKILL.md documentation
description: Extracting project management registry and command details
resource: agentmemory://observation/obs_mtd8e3gp_b7d5914d0e2a
tags: ["YAML registry", "CLI tool", "environment variables", "project management", "fileread"]
timestamp: 2026-08-28T17:34:12.742871+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

The user is reading the documentation for the productivity skill's project management system. This reveals how project data is stored in YAML files and how to interact with them via a Python management script.

## Facts
- The project registry is a `projects.yaml` file located within the specific profile directory.
- Default registry path is `~/.hermes/projects.yaml`.
- Named profile registry path uses `$HERMES_PROFILE` (e.g., `~/.hermes/profiles/cnc/projects.yaml`).
- The manager script is located at `~/.hermes/skills/productivity/projects/scripts/projects.py`.
- The `$HERMES_PROJECT_FILE` environment variable can override the registry location.

## Concepts
- YAML registry
- CLI tool
- environment variables
- project management

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md`

_Importance: 4 · Confidence: 1_
