---
type: CommandRun
title: Queried discovered_repos across Hermes profile databases
description: Ran sqlite3 counts and row dumps for personal, shop, cc, default profiles
resource: agentmemory://observation/obs_muqntft8_d2a2b578d966
tags: ["SQLite database", "discovered_repos", "Hermes profiles", "proyectos descubiertos", "commandrun"]
timestamp: 2026-10-02T07:46:45.448675+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

The command inspected the discovered_repos tables in Hermes profile SQLite databases to assess repository discovery state. Counts succeeded showing personal has 9 and shop has 10 discovered repos while cc and default are empty. The detailed row queries failed because the discovered_repos table lacks a "profile" column, resulting in parse errors and exit code 1.

## Facts
- Command iterated profiles: personal, shop, cc, default, querying discovered_repos counts and rows
- personal profile: 9 discovered repos; shop: 10; cc: 0; default: 0
- Row queries for personal and shop failed with: no such column: profile
- Exit code was 1 due to the column error on the detailed row queries

## Concepts
- SQLite database
- discovered_repos
- Hermes profiles
- proyectos descubiertos

## Files
- `~/.hermes/profiles/personal/projects.db`
- `~/.hermes/profiles/shop/projects.db`
- `~/.hermes/profiles/cc/projects.db`
- `~/.hermes/profiles/default/projects.db`

_Importance: 5 · Confidence: 1_
