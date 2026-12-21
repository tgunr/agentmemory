---
type: CommandRun
title: Grep found localhost:3111 references in Hermes and agentmemory files
description: Searched ~/.hermes/scripts and /Volumes/AI/agentmemory-hooks for port 3111 references
resource: agentmemory://observation/obs_mxvy7ygp_77757ba7dfb5
tags: ["localhost:3111 port reference", "Hermes agentmemory integration", "grep search configuration", "agentmemory-hooks", "commandrun"]
timestamp: 2026-12-20T14:35:56.857241+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

A code execution searched two directories for references to localhost:3111 or 127.0.0.1:3111. The grep found 19 matching files, including Python agent scripts and shell wrapper scripts in both the Hermes tools directory and the agentmemory-hooks volume. This indicates port 3111 is configured across multiple integration points between OKF/Hermes and AgentMemory systems.

## Facts
- Tool execute_code ran a Python grep via hermes_tools.terminal searching for 'localhost:3111|127.0.0.1:3111'
- Search completed successfully with exit_code 0, duration 4269ms, no error
- 19 files matched across ~/.hermes/scripts and /Volumes/AI/agentmemory-hooks
- Matched Python scripts include okf_to_agentmemory.py, am.py, action.py, migrate_mcp.py, am_to_basic_memory.py, grok_tag.py
- Matched shell scripts include mirror-okf.sh, agentmemory-wrapper.sh, agentmemory-standalone.sh, session-start.sh, session-end.sh, cleanup-stale-sessions.sh
- Several .bak and __pycache__ files also contained references

## Concepts
- localhost:3111 port reference
- Hermes agentmemory integration
- grep search configuration
- agentmemory-hooks

## Files
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/Users/davec/.hermes/scripts/am.py`
- `/Users/davec/.hermes/scripts/action.py`
- `/Users/davec/.hermes/scripts/migrate_mcp.py`
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`
- `/Users/davec/.hermes/scripts/grok_tag.py`
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`
- `/Volumes/AI/agentmemory-hooks/agentmemory-standalone.sh`
- `/Volumes/AI/agentmemory-hooks/session-start.sh`
- `/Volumes/AI/agentmemory-hooks/session-end.sh`
- `/Volumes/AI/agentmemory-hooks/cleanup-stale-sessions.sh`

_Importance: 5 · Confidence: 1_
