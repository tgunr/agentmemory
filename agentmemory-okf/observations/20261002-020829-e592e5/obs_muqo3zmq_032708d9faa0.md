---
type: CommandRun
title: SQLite ATTACH merge of discovered_repos partially failed
description: Ran in ~/.hermes; personal→root succeeded (9 rows), shop→cc failed with "no such table: src.discovered_repos"
resource: agentmemory://observation/obs_muqo3zmq_032708d9faa0
tags: ["SQLite ATTACH database", "INSERT OR IGNORE merge", "discovered_repos table", "database replication", "commandrun"]
timestamp: 2026-10-02T07:54:57.696365+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

Attempted to merge discovered_repos tables between Hermes profile databases using SQLite ATTACH. The personal→root copy succeeded, adding 9 repositories. The shop→cc copy failed because src.discovered_repos did not exist in the attached shop database, leaving cc with 0 repositories. The shell exited 0 despite the error.

## Facts
- Working directory: ~/.hermes
- personal→root: ATTACH 'profiles/personal/projects.db' AS src; INSERT OR IGNORE INTO discovered_repos(root,label,last_seen) SELECT ... FROM src.discovered_repos; inserted 9 rows
- Root discovered_repos count after merge: 9
- shop→cc: ATTACH '../shop/projects.db' AS src; same INSERT pattern; parse error "no such table: src.discovered_repos"
- cc discovered_repos count after failed merge: 0
- Exit code was 0 despite the second command erroring

## Concepts
- SQLite ATTACH database
- INSERT OR IGNORE merge
- discovered_repos table
- database replication

## Files
- `~/.hermes/projects.db`
- `~/.hermes/profiles/personal/projects.db`
- `~/.hermes/profiles/cc/projects.db`
- `~/.hermes/profiles/shop/projects.db`

_Importance: 5 · Confidence: 1_
