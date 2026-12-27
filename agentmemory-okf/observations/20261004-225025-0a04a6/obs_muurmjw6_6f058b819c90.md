---
type: Search
title: Searched for agent_dir references in bootstrap.py
description: Post-tool-call search_files hook for pattern agent_dir|AGENT_DIR|_agent_dir(
resource: agentmemory://observation/obs_muurmjw6_6f058b819c90
tags: ["agent directory discovery", "_agent_dir function", "hermes-agent", "bootstrap.py", "search"]
timestamp: 2026-10-05T04:44:27.316633+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

A search_files call was made to locate agent_dir related code in bootstrap.py. The search found the _agent_dir() function which implements last-resort agent directory discovery by resolving the hermes CLI launcher and walking up to find run_agent.py. With 104 total matches and results truncated, additional searching may be needed to capture all references.

## Facts
- Searched /Users/davec/hermes-webui/bootstrap.py with pattern: agent_dir\s*=|AGENT_DIR|_agent_dir\(
- Total match count: 104 (lower bound), results truncated at 30 matches
- Found _agent_dir() function implementation around lines 144-207 in bootstrap.py
- Function uses shutil.which("hermes") to locate the hermes CLI, then reads run_agent.py origin to resolve agent install root
- Docstring (lines 138-142) describes last-resort agent directory discovery after explicit candidates like HERMES_WEBUI_AGENT_DIR and $HERMES_HOME/hermes-agent miss
- Search results were truncated; hint suggests using offset=30 or narrower pattern/file_glob

## Concepts
- agent directory discovery
- _agent_dir function
- hermes-agent
- bootstrap.py

## Files
- `/Users/davec/hermes-webui/bootstrap.py`

_Importance: 4 · Confidence: 1_
