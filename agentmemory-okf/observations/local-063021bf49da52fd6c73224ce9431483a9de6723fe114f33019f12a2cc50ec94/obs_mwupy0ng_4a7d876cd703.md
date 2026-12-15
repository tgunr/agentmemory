---
type: CommandRun
title: Git Branch and Remote Divergence Analysis
description: Checking repository state and upstream synchronization
resource: agentmemory://observation/obs_mwupy0ng_4a7d876cd703
tags: ["git branch -vv", "git rev-list count", "remote divergence", "upstream vs origin", "commandrun"]
timestamp: 2026-11-24T13:16:47.692507+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 1
---
# Summary

The command analyzed the relationship between local, origin, and upstream branches. It revealed a massive divergence where the origin/main is significantly different from the upstream/main, indicating a large amount of unmerged work or a highly outdated upstream reference.

## Facts
- Local 'main' is at 97b7187a78 [origin/main]
- Upstream 'main' is at 77a30e9127, which is 3442 commits ahead of upstream/main
- There is a significant divergence: 15,668 commits exist in upstream/main..origin/main
- The local 'local' branch is ahead of origin/local by 3 commits

## Concepts
- git branch -vv
- git rev-list count
- remote divergence
- upstream vs origin

## Files
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
