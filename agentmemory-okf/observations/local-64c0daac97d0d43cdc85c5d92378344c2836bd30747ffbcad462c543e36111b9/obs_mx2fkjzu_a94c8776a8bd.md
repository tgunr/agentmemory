---
type: CommandRun
title: List root projects from SQLite database
description: Querying ~/.hermes/projects.db for active non-archived projects
resource: agentmemory://observation/obs_mx2fkjzu_a94c8776a8bd
tags: ["SQLite", "project management", "database query", "commandrun"]
timestamp: 2026-11-29T22:48:32.826876+00:00
source: agentmemory
session_id: local-64c0daac97d0d43cdc85c5d92378344c2836bd30747ffbcad462c543e36111b9
importance: 3
confidence: 1
---
# Summary

The agent executed a sqlite3 command to list all active, non-archived root projects. This provides a directory structure of managed project workspaces across various volumes and local paths.

## Facts
- Database path: ~/.hermes/projects.db
- Query returned 14 top-level projects
- Fields retrieved: id, slug, name, primary_path

## Concepts
- SQLite
- project management
- database query

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
