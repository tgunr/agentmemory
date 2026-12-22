---
type: CommandRun
title: Hermes default project list vs database count discrepancy
description: Terminal investigation in ~/.hermes
resource: agentmemory://observation/obs_muqo21f9_e9021c18ac04
tags: ["Hermes CLI", "project list", "sqlite3", "profile database", "commandrun"]
timestamp: 2026-10-02T07:53:26.706755+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

Ran a terminal command in ~/.hermes to list default projects via CLI and inspect the underlying SQLite database. The CLI displays 14 projects but sqlite3 reports zero rows in the projects table, indicating a discrepancy between the CLI's project source and the database contents.

## Facts
- CLI `hermes -p default project list` shows 14 projects including website, openwarp, designs, develop, personal_recipies, personal_banking
- profiles/default/projects.db is 40960 bytes, mtime Jul 30 05:41
- sqlite3 `select count(*) from projects;` returns 0
- Exit code 0, no error reported

## Concepts
- Hermes CLI
- project list
- sqlite3
- profile database

## Files
- `~/.hermes/profiles/default/projects.db`

_Importance: 4 · Confidence: 1_
