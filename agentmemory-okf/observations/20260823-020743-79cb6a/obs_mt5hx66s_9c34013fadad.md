---
type: Search
title: Searched update_cmd.py for git update and branch-handling functions
description: post_tool_call hook, search_files on hermes_cli/update_cmd.py
resource: agentmemory://observation/obs_mt5hx66s_9c34013fadad
tags: ["git update command", "upstream remote management", "ZIP fallback", "force push", "search"]
timestamp: 2026-08-23T07:38:49.871897+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 5
confidence: 1
---
# Summary

A search_files call located git update logic in update_cmd.py, revealing branch-safety guards in the ZIP fallback path, upstream remote management helpers, and a force-push to origin main. Results were truncated at 190 matches, so not all pattern hits were captured.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py for patterns including _do_git_update, _git_pull_or_clone, _update_checkout, _perform_update, _cmd_update_impl, "main", upstream_remote, _resolve_update_target, git_cmd + ["pull"], git_cmd + ["checkout"]
- 190 total matches found; output truncated
- Lines 1450-1465: ZIP fallback refuses --branch when branch != "main" to prevent silent-divergence bug where updates would silently come from main
- Line 1452: pre_update_version = _read_project_version() snapshots version before files are replaced (prime-agent#630 port)
- Lines 2254-2265: _has_upstream_remote() checks for upstream remote via git remote get-url upstream
- Lines 2267-2271: _add_upstream_remote() adds OFFICIAL_REPO_URL as upstream remote
- Lines 2316-2321: force push to origin main with --force-with-lease

## Concepts
- git update command
- upstream remote management
- ZIP fallback
- force push

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py`

_Importance: 5 · Confidence: 1_
