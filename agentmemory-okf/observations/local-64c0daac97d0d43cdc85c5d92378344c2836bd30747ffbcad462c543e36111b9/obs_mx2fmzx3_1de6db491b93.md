---
type: CommandRun
title: Query projects.db for xtool-studio project record
description: SQLite lookup by slug and name returned no rows
resource: agentmemory://observation/obs_mx2fmzx3_1de6db491b93
tags: ["SQLite query", "project registry lookup", "~/.hermes/projects.db", "commandrun"]
timestamp: 2026-11-29T22:50:26.775563+00:00
source: agentmemory
session_id: local-64c0daac97d0d43cdc85c5d92378344c2836bd30747ffbcad462c543e36111b9
importance: 3
confidence: 1
---
# Summary

A terminal tool ran a SQLite query against ~/.hermes/projects.db to locate a project named "Xtool Studio" by slug or case-insensitive name. The query succeeded but returned zero rows, indicating no such project record exists in the local projects database. This suggests the project has not been registered yet or uses a different slug/name.

## Facts
- Command: sqlite3 ~/.hermes/projects.db "SELECT id, slug, name, primary_path FROM projects WHERE slug = 'xtool-studio' OR lower(name) = lower('Xtool Studio')"
- Exit code 0, no error, duration 95ms
- Output was empty string — no project row matches slug 'xtool-studio' or name 'Xtool Studio'
- projects.db schema columns observed: id, slug, name, primary_path

## Concepts
- SQLite query
- project registry lookup
- ~/.hermes/projects.db

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
