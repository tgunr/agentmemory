---
type: Search
title: Search for branch references in Hermes agent codebase
description: Ran grep via terminal to find .py files containing "branch" under hermes-agent
resource: agentmemory://observation/obs_munxdnac_ae1d437deb7a
tags: ["branch", "grep code search", "Hermes agent", "search"]
timestamp: 2026-09-30T09:51:06.274212+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

Executed a code search to locate where "branch" is referenced in the Hermes agent source, likely to identify branch-handling logic in the agent core. The search surfaced 10 Python files across the tools and hermes_cli packages plus one pip dependency file. Results narrow down candidate files for further inspection of branch-related behavior.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/ recursively for files containing "branch", excluding pycache, web_routers, and test directories
- Found 10 matching files, including an unrelated pip site-packages entry (bazaar.py)
- Relevant agent files: tools/subagent_worktree.py, tools/self_repo_guard.py, hermes_cli/source_stamp.py, hermes_cli/version_info.py, hermes_cli/sessions_cmd.py, hermes_cli/source_releases.py, hermes_cli/skills_hub.py, hermes_cli/update_completion.py, hermes_cli/session_filters.py
- Command completed successfully with exit_code 0

## Concepts
- branch
- grep code search
- Hermes agent

## Files
- `/Users/davec/.hermes/hermes-agent/tools/subagent_worktree.py`
- `/Users/davec/.hermes/hermes-agent/tools/self_repo_guard.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/source_stamp.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/version_info.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/sessions_cmd.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/source_releases.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/skills_hub.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_completion.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/session_filters.py`

_Importance: 5 · Confidence: 1_
