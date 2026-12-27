---
type: CommandRun
title: Git commit fails with resource deadlock on COMMIT_EDITMSG
description: imgtagplus repo, taxonomy autocomplete feature commit
resource: agentmemory://observation/obs_mwz9h0z5_f07ebf1a1d37
tags: ["git commit", "resource deadlock", "Git", "taxonomy autocomplete", "localStorage persistence", "commandrun"]
timestamp: 2026-11-27T17:34:31.985057+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A compound git command to stage main.js and taxonomy-ui.css, remove duplicate taxonomy-ui 2.css, and commit taxonomy autocomplete quick-chips + batch selection failed with exit code 128 because Git could not open .git/COMMIT_EDITMSG due to a resource deadlock. The commit message describes frontend features including WORKSHOP_VOCAB autocomplete source, localStorage recent tags (max 30), .ac-match highlighting, axis short labels, VALUE_LIST_BY_AXIS fallback mirror, and batch-selected gallery card styling.

## Facts
- Command attempted: git add imgtagplus/static/main.js imgtagplus/static/taxonomy-ui.css && git rm -q "imgtagplus/static/taxonomy-ui 2.css" && git commit -m "feat(viewer): taxonomy autocomplete quick-chips + batch selection..." && git log --oneline -2 && git status --short
- Error: fatal: could not open '.git/COMMIT_EDITMSG': Resource deadlock avoided (exit code 128)
- Workdir: /Users/davec/Desktop/DXF/imgtagplus
- Duration: 297ms; task ID: 20261005_021022_78c10e; tool call ID: call-87bb275a-8575-4c57-a3b8-c4de458ecfcd

## Concepts
- git commit
- resource deadlock
- Git
- taxonomy autocomplete
- localStorage persistence

## Files
- `imgtagplus/static/main.js`
- `imgtagplus/static/taxonomy-ui.css`
- `imgtagplus/static/taxonomy-ui 2.css`

_Importance: 5 · Confidence: 1_
