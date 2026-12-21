---
type: CommandRun
title: Hermes agent environment variables inspected
description: Terminal env dump filtered for SESSION and HERMES keys
resource: agentmemory://observation/obs_mtd80czj_9cc1dd403f1e
tags: ["Environment variables", "Hermes agent configuration", "Session management", "环境变量", "会话管理", "commandrun"]
timestamp: 2026-08-28T17:23:31.901005+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

A terminal command dumped environment variables filtered for session and Hermes keys, revealing an active Hermes agent environment. The session (ID 20260828_122050_a979c1) runs via TUI with agent source at /Users/davec/.hermes/hermes-agent, user home /Users/davec, and standard timeouts of 1800 seconds for agent and turn lease operations.

## Facts
- HERMES_AGENT=true confirms an active Hermes agent runtime
- AI_AGENT=hermes-agent identifies the agent role
- HERMES_SESSION_ID=20260828_122050_a979c1 is the current session identifier
- HERMES_SESSION_SOURCE=tui indicates a terminal user interface session
- HERMES_PYTHON_SRC_ROOT=/Users/davec/.hermes/hermes-agent is the agent source root
- HERMES_REAL_HOME=/Users/davec is the user home directory
- HERMES_INTERACTIVE=1 and HERMES_QUIET=1 control session interactivity
- HERMES_AGENT_TIMEOUT=1800 and HERMES_TURN_LEASE_TIMEOUT=1800 set operation timeouts
- HERMES_MAX_ITERATIONS=150 limits agent iterations
- PATH includes /Users/davec/.hermes/profiles/cc/bin for Hermes tooling

## Concepts
- Environment variables
- Hermes agent configuration
- Session management
- 环境变量
- 会话管理

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/profiles/cc/bin`

_Importance: 4 · Confidence: 1_
