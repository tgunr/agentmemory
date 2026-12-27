---
type: CommandRun
title: Git cherry comparison of branches against main
description: Ran in ~/.hermes/hermes-agent to count unique and shared commits per branch
resource: agentmemory://observation/obs_mxiy18tw_59f8643fcdc6
tags: ["git cherry", "branch divergence analysis", "commandrun"]
timestamp: 2026-12-11T12:09:43.412972+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

Ran git cherry against main for six branches in the Hermes agent repository to quantify branch divergence. projects/nesting has the most unique commits (21), while update_hermes_0234 has equal unique and shared counts (8 each). The command completed successfully with exit code 0.

## Facts
- Command compared 6 branches against main: projects/nesting, develop, merge_project, update_hermes_0234, projects/hierarchy, local
- projects/nesting: 21 unique commits, 14 already in main
- develop: 10 unique commits, 8 already in main
- merge_project: 10 unique commits, 8 already in main
- update_hermes_0234: 8 unique commits, 8 already in main
- projects/hierarchy: 11 unique commits, 6 already in main
- local: 9 unique commits, 6 already in main
- Exit code 0, no error, duration 24751 ms

## Concepts
- git cherry
- branch divergence analysis

## Files
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
