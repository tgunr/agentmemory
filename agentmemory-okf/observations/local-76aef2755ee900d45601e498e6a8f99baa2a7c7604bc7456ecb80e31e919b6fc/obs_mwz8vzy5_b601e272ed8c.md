---
type: CommandRun
title: Search SKILL.md for scaffold and migration rules
description: Searching project skill documentation for project setup constraints
resource: agentmemory://observation/obs_mwz8vzy5_b601e272ed8c
tags: ["project scaffolding", "cloud migration", "database-driven metadata", "directory structure", "commandrun"]
timestamp: 2026-11-27T17:18:10.877413+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 7
confidence: 1
---
# Summary

The agent searched the SKILL.md file to understand the mandatory procedures for project scaffolding and cloud migration. This reveals critical constraints on how new projects must be initialized and where they should be stored.

## Facts
- Scaffold=no means skip directory creation (work/, assets/, etc.), brief, and git init, but still register in projects.db and create the bare directory.
- Migration must be explicitly asked if the path is on iCloud or Nextcloud; never migrate silently.
- Canonical top-level project path is /Volumes/projects/<PROJECT_NAME>.
- projects.yaml is retired; all metadata must be in projects.db.

## Concepts
- project scaffolding
- cloud migration
- database-driven metadata
- directory structure

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/project-new/SKILL.md`

_Importance: 7 · Confidence: 1_
