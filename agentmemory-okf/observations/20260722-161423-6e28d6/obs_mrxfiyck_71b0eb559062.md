---
type: FileRead
title: Read CLI command completions implementation
description: Inspecting commands.py for auto-completion logic
resource: agentmemory://observation/obs_mrxfiyck_71b0eb559062
tags: ["CLI auto-completion", "MCP servers", "gateway configuration", "agent personalities", "fileread"]
timestamp: 2026-07-23T11:29:55.553823+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 3
confidence: 1
---
# Summary

The user is inspecting the implementation of command completion logic in the Hermes CLI. This reveals how various sub-commands like /handoff and /personality resolve their arguments from configurations.

## Facts
- The file contains static methods for generating CLI completions for MCP servers, handoffs, and personalities.
- _handoff_completions uses load_gateway_config to list connected platforms and shows the home channel in metadata.
- _personality_completions resolves personality names from cli_config (agent.personalities).
- _personality_completions includes a special 'none' option to clear personality overlays.

## Concepts
- CLI auto-completion
- MCP servers
- gateway configuration
- agent personalities

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 3 · Confidence: 1_
