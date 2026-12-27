---
type: CommandRun
title: git update-ref failed due to reflog resource deadlock
description: imgtagplus repo at /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_mwz9lgvr_5af9e5f6b7f7
tags: ["git reflog", "resource deadlock", "git update-ref", "commandrun"]
timestamp: 2026-11-27T17:37:59.223635+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

The agent tried to update the main branch ref to commit 5bc9a48 using git update-ref, but Git could not append to the reflog file due to a resource deadlock. The ref stayed at 1f23e68, and the shell exit code was 0 because the error was masked by the head pipe. The working tree has uncommitted modifications to static assets.

## Facts
- Command attempted: git update-ref refs/heads/main 5bc9a48191312c575aabf49fbd2ce7b7ff74869c
- Error: unable to append to '.git/logs/refs/heads/main': Resource deadlock avoided
- Current main ref remains at 1f23e68f7d57fd52982d4ee4bd188cba9d986746
- Working tree changes: M main.js, D taxonomy-ui 2.css, M taxonomy-ui.css
- Exit code was 0 because the failing git command was piped through head, masking the error

## Concepts
- git reflog
- resource deadlock
- git update-ref

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.git/logs/refs/heads/main`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/taxonomy-ui.css`

_Importance: 5 · Confidence: 1_
