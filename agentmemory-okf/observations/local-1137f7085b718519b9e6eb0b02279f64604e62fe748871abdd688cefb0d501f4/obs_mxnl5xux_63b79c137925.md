---
type: CommandRun
title: Investigate git hooks and remote repository state
description: Checking for pre-push hooks and git configuration
resource: agentmemory://observation/obs_mxnl5xux_63b79c137925
tags: ["git hooks", "core.hooksPath", "git ls-remote", "commandrun"]
timestamp: 2026-12-14T18:08:18.345818+00:00
source: agentmemory
session_id: local-1137f7085b718519b9e6eb0b02279f64604e62fe748871abdd688cefb0d501f4
importance: 4
confidence: 1
---
# Summary

The agent attempted to locate a pre-push git hook and verify the current remote repository state. It discovered that git hooks are being managed via a custom core.hooksPath in a submodule directory rather than the standard .git/hooks location.

## Facts
- .git/hooks/pre-push is not a directory
- core.hooksPath is set to /Users/davec/.hermes/.git/modules/hermes-agent/hooks
- Remote origin main hash is 97b7187a78cca16fca663b68bff220b65de6116c

## Concepts
- git hooks
- core.hooksPath
- git ls-remote

## Files
- `.git/hooks/pre-push`

_Importance: 4 · Confidence: 1_
