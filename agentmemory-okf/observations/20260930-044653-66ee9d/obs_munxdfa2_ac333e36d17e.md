---
type: CommandRun
title: Found branch command implementations via grep
description: Searched hermes_cli directory for branch-related function definitions
resource: agentmemory://observation/obs_munxdfa2_ac333e36d17e
tags: ["git branch command implementation", "code search / grep", "hermes_cli architecture", "commandrun"]
timestamp: 2026-09-30T09:50:55.896261+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

Ran a code search to locate branch command implementations across the Hermes CLI codebase. The grep identified multiple branch-related functions spread across web routers, skills hub, status bar, and update maintenance modules, providing a map of where git branch logic lives in the application.

## Facts
- Executed grep command searching for def.*branch, branch_cmd, or _handle_branch patterns in /Users/davec/.hermes/hermes-agent/hermes_cli/
- Found _sweep_bytecode_after_update in update_cmd_maint.py:807
- Found _fs_git_branch in web_routers/files.py:245
- Found git_branches_route, git_base_branches_route, and git_branch_switch_route in web_routers/git.py (lines 114, 119, 208)
- Found default_branch handling logic in skills_hub.py (lines 1220-1252)
- Found current_git_branch in status_bar_git.py:37

## Concepts
- git branch command implementation
- code search / grep
- hermes_cli architecture

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd_maint.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/files.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/git.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/skills_hub.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/status_bar_git.py`

_Importance: 5 · Confidence: 1_
