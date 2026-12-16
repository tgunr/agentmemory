---
type: Error
title: Failed to write documentation file
description: skill_manage write_file rejected
resource: agentmemory://observation/obs_msdid733_e9237f2041bb
tags: ["skill management", "curator adoption", "MCP Router authentication", "error"]
timestamp: 2026-08-03T17:33:44.604557+00:00
source: agentmemory
session_id: 20260803_122902_f4daff
importance: 4
confidence: 1
---
# Summary

The agent attempted to save a research document regarding MCP Router authentication and API endpoints, but the operation failed because the target skill is user-owned and not managed by the curator. The system requires explicit adoption of the skill before it can be autonomously curated.

## Facts
- Attempted to write 'references/http-api-auth.md' containing MCP Router HTTP API and Auth details.
- Error: 'Refusing background curator write_file for skill 'mcp-router-guide': the skill is not curator-managed'.
- Resolution suggested: Run 'hermes curator adopt mcp-router-guide' to opt it in.

## Concepts
- skill management
- curator adoption
- MCP Router authentication

## Files
- `references/http-api-auth.md`

_Importance: 4 · Confidence: 1_
