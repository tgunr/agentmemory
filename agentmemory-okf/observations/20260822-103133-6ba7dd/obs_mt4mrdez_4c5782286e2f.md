---
type: CommandRun
title: Investigate hermes mcp and hermes CLI reload/restart flags
description: Checking for configuration management commands in hermes tools
resource: agentmemory://observation/obs_mt4mrdez_4c5782286e2f
tags: ["CLI flags", "tool configuration", "skill preloading", "commandrun"]
timestamp: 2026-08-22T17:06:31.205853+00:00
source: agentmemory
session_id: 20260822_103133_6ba7dd
importance: 3
confidence: 1
---
# Summary

The user attempted to find commands related to reloading, restarting, or toggling tools within the hermes and hermes mcp interfaces. Results indicate tool selection is managed via a 'configure' command in mcp, but no direct reload/restart flags were found in the base CLI.

## Facts
- hermes mcp provides a 'configure (config)' command to toggle tool selection
- hermes CLI does not have explicit reload or restart flags in the help output
- hermes CLI supports '--skills' for preloading skills and '--ignore-rules' for skipping rule auto-injection

## Concepts
- CLI flags
- tool configuration
- skill preloading

_Importance: 3 · Confidence: 1_
