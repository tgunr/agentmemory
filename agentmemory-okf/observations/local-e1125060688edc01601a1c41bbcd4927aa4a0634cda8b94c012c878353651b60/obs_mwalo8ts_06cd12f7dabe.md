---
type: CommandRun
title: Git folder import analysis across 39 repository pairs
description: Ran in /Volumes/alpha/sources/FactorWork comparing HEAD to bitbucket remotes since base b677a47
resource: agentmemory://observation/obs_mwalo8ts_06cd12f7dabe
tags: ["git history analysis", "monorepo subfolder audit", "rev-list --full-history", "git diff --numstat", "commandrun"]
timestamp: 2026-11-10T11:21:49.721569+00:00
source: agentmemory
session_id: local-e1125060688edc01601a1c41bbcd4927aa4a0634cda8b94c012c878353651b60
importance: 5
confidence: 1
---
# Summary

A Python script was executed via terminal to audit git history for 39 repository/folder pairs. It counts commits imported since base commit b677a47 that touch each folder, finds the oldest such commit date, and computes content-lag statistics (adds/deletes/modifies) between HEAD folder content and the corresponding bitbucket remote master. The total of 383 imported commits indicates substantial submodule/folder migration activity being reviewed.

## Facts
- Working directory: /Volumes/alpha/sources/FactorWork
- Base commit: b677a47; compared against git HEAD
- Remote tracking refs: refs/remotes/bitbucket/{repo}/master
- 39 repo/folder pairs analyzed (e.g., facl/acl, ffactorfinder/FactorFinder, ffolders/folder)
- Total imported commits counted: 383
- Highest imported count: ffolders/folder with 78 commits, oldest 2011-12-09
- Highest content modifications: fjs-script/js-script with 28 modified files
- Largest deletion lag: cnc/cnc with 63 folder_only deletions
- Oldest import date across pairs: 2011-11-29 (fexplain/explain)
- Newest import dates: 2023-02-11 (fgrbl/grbl, fstabby/stabby, gadget-play/gadget-play)

## Concepts
- git history analysis
- monorepo subfolder audit
- rev-list --full-history
- git diff --numstat

## Files
- `/Volumes/alpha/sources/FactorWork`

_Importance: 5 · Confidence: 1_
