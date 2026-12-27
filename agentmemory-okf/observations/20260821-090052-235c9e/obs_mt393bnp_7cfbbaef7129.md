---
type: CommandRun
title: grep finds HERMES_HOME override references in methods_tools.py
description: Session profile scoping in Hermes agent TUI gateway
resource: agentmemory://observation/obs_mt393bnp_7cfbbaef7129
tags: ["HERMES_HOME override", "profile scoping", "session management", "commandrun"]
timestamp: 2026-08-21T17:56:08.000016+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

The terminal command grep'd methods_tools.py for HERMES_HOME/profile_home references, revealing how the Hermes TUI gateway binds HERMES_HOME to session profiles for skill commands and cronjob scoping. The pattern uses set_hermes_home_override to bind and reset_hermes_home_override to restore, ensuring profile-scoped command resolution. This is the mechanism by which sessions isolate their Hermes home directory.

## Facts
- Command searched methods_tools.py for hermes_home/profile_home patterns
- Found references at lines 1210-1921 including imports from hermes_constants
- Key logic: line 1217 retrieves _profile_home from session, line 1219 calls set_hermes_home_override, line 1229 calls reset_hermes_home_override
- Additional override bind/reset pairs at lines 1708-1921 for cronjob scoping
- Pattern binds HERMES_HOME to session profile for get_skill_commands() and cronjob scoping

## Concepts
- HERMES_HOME override
- profile scoping
- session management

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
