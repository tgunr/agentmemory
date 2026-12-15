---
type: CommandRun
title: Pre-consolidation Backup of Hermes Config
description: Creating a snapshot of Hermes configuration and profile data
resource: agentmemory://observation/obs_muqn7yw5_87d6a471c0d2
tags: ["data backup", "configuration management", "profile synchronization", "commandrun"]
timestamp: 2026-10-02T07:30:03.746939+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

A comprehensive backup of the Hermes configuration, database files, and user profiles was performed in the ~/.hermes directory. This was done to ensure data integrity before performing a consolidation operation.

## Facts
- Backup directory: /Users/davec/.hermes_backups/preconsolidation_20261002_022958
- Backup size: 53M
- Files backed up: config.yaml, kanban.db, board.json, projects.db, projects.yaml, and multiple profile directories
- Profiles included: ai, cc, default, designer, ollama, personal, ranch, shop, systems

## Concepts
- data backup
- configuration management
- profile synchronization

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/kanban.db`
- `~/.hermes/projects.db`
- `~/.hermes/projects.yaml`
- `~/.hermes_backups/preconsolidation_20261002_022958`

_Importance: 5 · Confidence: 1_
