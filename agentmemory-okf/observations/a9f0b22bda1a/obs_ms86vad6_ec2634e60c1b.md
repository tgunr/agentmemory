---
type: discovery
title: Review Projects Skill Documentation
description: Analyzing the projects skill specification in SKILL.md
resource: agentmemory://observation/obs_ms86vad6_ec2634e60c1b
tags: ["project registry", "per-profile configuration", "SQLite vs YAML registry", "session linking", "CLI tool", "discovery"]
timestamp: 2026-07-31T00:13:02.385734+00:00
source: agentmemory
session_id: a9f0b22bda1a
importance: 5
confidence: 1
---
# Summary

The user inspected the SKILL.md file for the 'projects' skill to understand its data architecture and CLI usage. This reveals a dual-registry system (SQLite for sidebar, YAML for workspace tracking) and provides the command interface for managing project context and sessions.

## Facts
- The projects skill manages both a SQLite-backed registry for the Hermes Desktop sidebar and per-profile YAML registries.
- Per-profile YAML registry path: `~/.hermes/profiles/<name>/projects.yaml`.
- Per-profile SQLite registry path: `~/.hermes/profiles/<name>/projects.db`.
- Primary management script: `~/.hermes/skills/productivity/projects/scripts/projects.py`.
- Supports commands like list, create, update, archive, note, switch, detect, and session linking.
- Environment variables `HERMES_PROFILE` and `HERMES_PROJECT_FILE` control data location.

## Concepts
- project registry
- per-profile configuration
- SQLite vs YAML registry
- session linking
- CLI tool

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
