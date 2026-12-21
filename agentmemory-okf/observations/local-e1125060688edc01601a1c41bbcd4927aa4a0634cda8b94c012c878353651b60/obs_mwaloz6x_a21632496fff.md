---
type: CommandRun
title: Identified top-level folders lacking Bitbucket repositories
description: Git monorepo audit run in /Volumes/alpha/sources/FactorWork
resource: agentmemory://observation/obs_mwaloz6x_a21632496fff
tags: ["git monorepo audit", "Bitbucket repository mapping", "directory inventory", "commandrun"]
timestamp: 2026-11-10T11:22:23.840099+00:00
source: agentmemory
session_id: local-e1125060688edc01601a1c41bbcd4927aa4a0634cda8b94c012c878353651b60
importance: 4
confidence: 1
---
# Summary

A Python audit script compared top-level entries in the FactorWork git monorepo against a set of folders mapped to Bitbucket repositories, printing entries without a matching repo along with their monorepo commit counts. Thirty-two entries were identified as lacking Bitbucket repos, including config files, documentation, and various project folders, with overlays having the most commits at 22. This helps identify which parts of the monorepo are not mirrored or backed up in Bitbucket.

## Facts
- Working directory: /Volumes/alpha/sources/FactorWork
- Script compared git top-level entries (git ls-tree --name-only HEAD) against a set of 39 folders known to have Bitbucket repos
- 32 top-level entries were found with no corresponding Bitbucket repository
- Commit counts come from git rev-list --count --full-history HEAD -- <entry> (monorepo history only)
- Entries with highest commit counts among unmapped folders: overlays (22), ML (10), options (10), .gitignore (10), gcode (10), wx (9)

## Concepts
- git monorepo audit
- Bitbucket repository mapping
- directory inventory

## Files
- `/Volumes/alpha/sources/FactorWork`

_Importance: 4 · Confidence: 1_
