---
type: CommandRun
title: List Hermes skills matching MCP, config, legal, evict, tenant
description: Terminal grep over /Users/davec/.hermes/skills/
resource: agentmemory://observation/obs_mu5j9h6q_bbf39e8767be
tags: ["directory listing", "grep pattern matching", "Hermes skills", "MCP", "commandrun"]
timestamp: 2026-09-17T12:56:05.951527+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 2
confidence: 1
---
# Summary

The terminal command listed skill directories under /Users/davec/.hermes/skills/ and filtered them case-insensitively for MCP, config, legal, evict, or tenant. Five directories matched: config, configuration, mcp, mcp-router-guide, and texas-landlord-tenant. The command succeeded with exit code 0.

## Facts
- Command: ls /Users/davec/.hermes/skills/ | grep -i "mcp\|config\|legal\|evict\|tenant"
- Matching directories: config, configuration, mcp, mcp-router-guide, texas-landlord-tenant
- Exit code: 0, no error

## Concepts
- directory listing
- grep pattern matching
- Hermes skills
- MCP

## Files
- `/Users/davec/.hermes/skills/`

_Importance: 2 · Confidence: 1_
