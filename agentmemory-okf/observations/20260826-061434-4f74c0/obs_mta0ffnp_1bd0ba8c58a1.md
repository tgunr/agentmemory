---
type: Search
title: Profile config pattern search across Hermes agent codebase
description: Searched *.py files for profile config, merge, and load patterns
resource: agentmemory://observation/obs_mta0ffnp_1bd0ba8c58a1
tags: ["profile configuration management", "config merge logic", "MCP server profile config", "secret scope isolation", "search"]
timestamp: 2026-08-26T11:27:59.746749+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 3
confidence: 1
---
# Summary

A file search was run across the Hermes agent Python codebase looking for profile configuration, config merging, and profile loading patterns. The search returned 219 matches but was truncated. Key findings include config merge logic in cli.py that handles model default promotion, MCP server management in tui_gateway/methods_tools.py that reads/writes profile config.yaml, and isolated .env parsing in agent/secret_scope.py for secret scope isolation.

## Facts
- Search found 219 total matches across multiple Python files in /Users/davec/.hermes/hermes-agent
- Results truncated; hint suggests using offset=50 or narrowing pattern
- Matched files include cron/lifecycle_guard.py, tui_gateway/methods_tools.py, cli.py, agent/secret_scope.py, gateway/status.py
- cli.py line 577-582 contains logic promoting model.model to model.default when user config sets model but not default
- cli.py line 5358-5363 shows reasoning config resolution and explicit --reasoning flag handling without persistence
- tui_gateway/methods_tools.py has MCP server CRUD methods (list/add/remove) operating on profile config.yaml at lines 2011-2279
- agent/secret_scope.py load_env_file parses .env files without touching os.environ for isolated secret scope

## Concepts
- profile configuration management
- config merge logic
- MCP server profile config
- secret scope isolation

## Files
- `/Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/agent/secret_scope.py`
- `/Users/davec/.hermes/hermes-agent/gateway/status.py`

_Importance: 3 · Confidence: 1_
