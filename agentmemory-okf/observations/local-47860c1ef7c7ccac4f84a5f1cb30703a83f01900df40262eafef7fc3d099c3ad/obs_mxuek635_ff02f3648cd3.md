---
type: file_edit
title: Updated README grep pattern for API server env vars
description: popclip-hermes README.md line 127
resource: agentmemory://observation/obs_mxuek635_ff02f3648cd3
tags: ["shell script environment variable filtering", "grep extended regex", "README documentation", "file_edit"]
timestamp: 2026-12-19T12:37:48.113217+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 4
confidence: 1
---
# Summary

A patch tool modified the README.md documentation for popclip-hermes, tightening the grep pattern used when writing API server credentials to ~/.hermes/.env. The old pattern matched any variable starting with API_SERVER_, while the new extended regex only matches API_SERVER_ENABLED or API_SERVER_KEY specifically. This prevents unintended removal of other API_SERVER_ prefixed variables.

## Facts
- Changed grep command in README.md from grep -v '^API_SERVER_' to grep -v -E '^API_SERVER_(ENABLED|KEY)='
- File path: /home/davec/.hermes/kanban/workspaces/t_73196033/popclip-hermes/README.md
- Patch succeeded with diff showing exact line change
- The command filters out existing API_SERVER_ENABLED and API_SERVER_KEY lines before appending new ones

## Concepts
- shell script environment variable filtering
- grep extended regex
- README documentation

## Files
- `/home/davec/.hermes/kanban/workspaces/t_73196033/popclip-hermes/README.md`

_Importance: 4 · Confidence: 1_
