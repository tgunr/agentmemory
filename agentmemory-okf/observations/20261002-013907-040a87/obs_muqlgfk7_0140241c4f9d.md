---
type: CommandRun
title: Query Hermes session/project DBs
description: Inspect source session cwd, default projects.db schema, and cwd distribution
resource: agentmemory://observation/obs_muqlgfk7_0140241c4f9d
tags: ["SQLite introspection", "Hermes session state database", "project-to-folder mapping", "cwd attribution", "multi-profile data layout", "commandrun"]
timestamp: 2026-10-02T06:40:39.365553+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 5
confidence: 1
---
# Summary

Ran a sqlite investigation to determine the project/cwd context of a pinned cc-profile session and to understand how the default profile stores projects and session cwds. The source session has no recorded cwd or git root, and the default projects.db contains the expected schema but no populated project rows. Session cwd data is largely NULL or broad directories, indicating project attribution is sparse in the default profile.

## Facts
- Source session 20261002_011838_908e51 in /Users/davec/.hermes/profiles/cc/state.db has cwd=NULL, git_repo_root=NULL, pinned=1
- /Users/davec/.hermes/profiles/default/projects.db tables: projects, project_folders, project_meta, discovered_repos
- The projects LEFT JOIN project_folders query returned no rows (projects table appears empty)
- Default profile sessions cwd distribution (top 15): (null)=1085, /Users/davec=553, /Volumes/davec=83, /Users/davec/projects/Develop=56, /Volumes/AI=24, /Volumes/AI/agentmemory=7, /Users/davec/.hermes/hermes-agent=7, /=7, /Users/davec/Work/openwarp=5, /Users/davec/Work/tiltpal=4, /Volumes/www=3, /Volumes/AI/Servers/MCP=3, /Users/davec/Desktop/DXF=3, /Users/davec/.hermes=3, /Volumes/projects/Epoxy/Leveler=2
- Default-profile session DB is at /Users/davec/.hermes/state.db; per-profile DBs are under /Users/davec/.hermes/profiles/<profile>/
- Most sessions (1085) have NULL cwd; remaining cwds mostly point at home/generic roots rather than specific repos

## Concepts
- SQLite introspection
- Hermes session state database
- project-to-folder mapping
- cwd attribution
- multi-profile data layout

## Files
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/default/projects.db`
- `/Users/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
