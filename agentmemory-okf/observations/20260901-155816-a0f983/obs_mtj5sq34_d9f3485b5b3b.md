---
type: file_edit
title: Update verification script to include authentication
description: Modifying /tmp/am_verify.py to handle Bearer tokens
resource: agentmemory://observation/obs_mtj5sq34_d9f3485b5b3b
tags: ["API Authentication", "Bearer Token", "Environment Variables", "Python urllib", "file_edit"]
timestamp: 2026-09-01T21:08:13.453103+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

The verification script was updated to support authenticated requests. It now includes logic to automatically locate and load the required API secret from the local environment or a configuration file.

## Facts
- Added load_secret() function to retrieve AGENTMEMORY_SECRET from ~/.agentmemory/.env or environment variables.
- Updated search() function to accept a secret and include it in the Authorization header.
- The script targets the AgentMemory search endpoint at http://127.0.0.1:3111/agentmemory/search.

## Concepts
- API Authentication
- Bearer Token
- Environment Variables
- Python urllib

## Files
- `/tmp/am_verify.py`

_Importance: 5 · Confidence: 1_
