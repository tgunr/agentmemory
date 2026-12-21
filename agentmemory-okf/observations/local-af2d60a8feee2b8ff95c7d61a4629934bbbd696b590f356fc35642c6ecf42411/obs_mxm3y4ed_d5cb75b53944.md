---
type: CommandRun
title: Git commit: scope discovered_repos by active profile
description: Command: git show 9aae281915 --stat
resource: agentmemory://observation/obs_mxm3y4ed_d5cb75b53944
tags: ["database row scoping by profile", "profile isolation", "git commit history", "profilo: isolamento delle righe discovered_repos", "commandrun"]
timestamp: 2026-12-13T17:18:33.925855+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 5
confidence: 1
---
# Summary

A git show command displayed commit 9aae281915, which fixes a profile-scoping bug in discovered_repos. The change ensures that repo scans from one profile do not leak into another profile's sidebar, and replace-scans only clear their own profile's rows. The fix was re-applied onto the upstream open_db/initialize structure.

## Facts
- Commit 9aae281915 by Dave Carlton, dated Fri Oct 30 11:00:26 2026
- Commit message: fix(projects): scope discovered_repos by active profile
- discovered_repos rows carry a profile column; scans from one profile's gateway no longer leak repos into another profile's sidebar
- Replace-scan only clears its own profile's rows
- Re-applied on upstream's open_db/initialize structure (fork commit 9a96b7338, issue #58215)
- 2 files changed: hermes_cli/projects_db.py (42 lines changed), tests/hermes_cli/test_projects_db.py (17 insertions)
- 47 insertions(+), 12 deletions(-)

## Concepts
- database row scoping by profile
- profile isolation
- git commit history
- profilo: isolamento delle righe discovered_repos

## Files
- `hermes_cli/projects_db.py`
- `tests/hermes_cli/test_projects_db.py`

_Importance: 5 · Confidence: 1_
