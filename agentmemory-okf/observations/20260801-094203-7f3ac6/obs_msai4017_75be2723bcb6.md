---
type: CommandRun
title: Counted 21 non-merge commits and diffstat between my_main and local/main
description: Git comparison of branch divergence in hermes-agent repo
resource: agentmemory://observation/obs_msai4017_75be2723bcb6
tags: ["git branch comparison", "git diff --stat", "commit count", "branch divergence", "lockfile changes", "commandrun"]
timestamp: 2026-08-01T15:03:16.987953+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 3
confidence: 1
---
# Summary

The agent measured how far the local/main branch is ahead of my_main: 21 non-merge commits touching 845 files with a net reduction of roughly 39k lines. The tail of the diffstat highlights website dependency and generated-data files (package-lock.json, package.json, extract-skills.py, model-catalog.json) as major change hotspots.

## Facts
- Command run in /Users/davec/.hermes/hermes-agent
- git log --oneline --no-merges my_main..local/main returns 21 commits
- git diff --stat my_main..local/main: 845 files changed, 26636 insertions(+), 65621 deletions(-)
- Largest change areas shown: website/package-lock.json (3571 lines changed), website/package.json (40), website/scripts/extract-skills.py (10), website/static/api/model-catalog.json (9)
- Net deletion-heavy diff (-38985 lines), suggesting dependency/lockfile removals or pruning
- exit_code 0, no error

## Concepts
- git branch comparison
- git diff --stat
- commit count
- branch divergence
- lockfile changes

## Files
- `website/package-lock.json`
- `website/package.json`
- `website/scripts/extract-skills.py`
- `website/static/api/model-catalog.json`

_Importance: 3 · Confidence: 1_
