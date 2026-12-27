---
type: CommandRun
title: git update-ref failed due to reflog resource deadlock
description: Terminal command run in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_mwz9kn1p_093fa582693a
tags: ["git update-ref", "reflog", "resource deadlock", "git refs", "commandrun"]
timestamp: 2026-11-27T17:37:20.557116+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

The agent attempted to update the main branch ref to a target commit using git update-ref, but Git could not append to the reflog due to a resource deadlock, so the ref was not moved. The working tree still has uncommitted modifications to static assets, indicating the repo is in a mid-change state.

## Facts
- Command: git update-ref refs/heads/main 5bc9a48191312c575aabf49fbd2ce7b7ff74869c
- Error: unable to append to '.git/logs/refs/heads/main': Resource deadlock avoided
- Ref remained at 1f23e68f7d57fd52982d4ee4bd188cba9d986746 (commit: feat(tags): propagate user keywords to similar images via feedback conditions)
- Working tree status: M imgtagplus/static/main.js, D "imgtagplus/static/taxonomy-ui 2.css", M imgtagplus/static/taxonomy-ui.css
- Shell exit code was 0 because the pipeline continued after the git failure

## Concepts
- git update-ref
- reflog
- resource deadlock
- git refs

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 5 · Confidence: 1_
