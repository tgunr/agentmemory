---
type: discovery
title: Agent memory API scoped vs unscoped search behavior
description: Direct API probe against local agentmemory service on port 3111
resource: agentmemory://observation/obs_mxvxh5by_acf31de23824
tags: ["agent memory API", "scoped vs unscoped search", "data isolation boundary", "bearer token authentication", "discovery"]
timestamp: 2026-12-20T14:15:06.045572+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 7
confidence: 1
---
# Summary

An API probe was run against the local agent memory service to compare scoped and unscoped search behavior. The scoped query with project and agentId returned no results, while the unscoped query returned prior observations including filesystem navigation output from a different session. This reveals that unscoped search crosses project/agent boundaries and can surface observations not intended for the requesting context.

## Facts
- Endpoint: http://127.0.0.1:3111/agentmemory/search with Bearer token from ~/.agentmemory/.env AGENTMEMORY_SECRET
- Scoped search (project: Work, agentId: hermes-4533112f5019d5eba6e6194b84ee56ce) returned empty results: {"format":"full","results":[],"tokens_used":0}
- Unscoped search (query only) returned observations including previous terminal output from ls command in /Users/davec/.hermes/hermes-agent
- Unscoped results include observation metadata: concepts, confidence, facts, exit_code, tool_calls_made, duration_seconds, kernel session info
- Probe executed via hermes_tools.terminal in Python execute_code tool

## Concepts
- agent memory API
- scoped vs unscoped search
- data isolation boundary
- bearer token authentication

## Files
- `~/.agentmemory/.env`

_Importance: 7 · Confidence: 1_
