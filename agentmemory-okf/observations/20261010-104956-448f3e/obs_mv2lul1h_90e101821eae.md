---
type: discovery
title: Merge conflict in resolve_source_release function
description: git diff hermes_cli/source_releases.py shows conflicting changes between HEAD and commit 158cd52a6bc6
resource: agentmemory://observation/obs_mv2lul1h_90e101821eae
tags: ["Git merge conflict", "resolve_source_release", "release metadata resolution", "channel pointers vs GitHub releases", "discovery"]
timestamp: 2026-10-10T16:24:53.762684+00:00
source: agentmemory
session_id: 20261010_104956_448f3e
importance: 5
confidence: 1
---
# Summary

A git diff of hermes_cli/source_releases.py revealed an unresolved merge conflict in the resolve_source_release function between HEAD and commit 158cd52a6bc6. The conflict concerns the function signature (presence of a pointer: bool = True parameter) and docstring wording about whether channel pointers or GitHub's latest published release take precedence for stable/canary release metadata.

## Facts
- File: hermes_cli/source_releases.py, function resolve_source_release
- HEAD version omits the pointer parameter; other branch adds pointer: bool = True
- Commit 158cd52a6bc6 message: fix(update): stable is the latest published GitHub release, never an R2 record
- Conflict centers on whether R2 channel pointers outrank GitHub's release listing or vice versa
- Diff context lines around function at lines 240-294 region

## Concepts
- Git merge conflict
- resolve_source_release
- release metadata resolution
- channel pointers vs GitHub releases

## Files
- `hermes_cli/source_releases.py`

_Importance: 5 · Confidence: 1_
