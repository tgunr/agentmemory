---
type: CommandRun
title: Trace git update logic in hermes_cli
description: Investigating where git pull and branch resolution occur
resource: agentmemory://observation/obs_mt5hy5gm_945123b4e2c4
tags: ["git update mechanism", "branch resolution", "subprocess execution", "commandrun"]
timestamp: 2026-08-23T07:39:35.586616+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 5
confidence: 1
---
# Summary

The agent searched for the implementation details of the update mechanism. It identified the specific line where 'git pull' is called and located the branch resolution function and the official repository URL.

## Facts
- git pull is executed at line 2419 of hermes_cli/update_cmd.py using `git_cmd + ["pull", "--ff-only", "upstream", "main"]`
- `_resolve_update_branch` is defined in `hermes_cli/main.py` at line 10110
- OFFICIAL_REPO_URL is "https://github.com/NousResearch/hermes-agent.git"
- The update process involves a git pull followed by a Python-dependency install within a shared try block

## Concepts
- git update mechanism
- branch resolution
- subprocess execution

## Files
- `hermes_cli/update_cmd.py`
- `hermes_cli/main.py`

_Importance: 5 · Confidence: 1_
