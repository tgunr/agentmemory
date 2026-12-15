---
type: CommandRun
title: List API keys in environment file
description: Searching for API key patterns in ~/.hermes/.env
resource: agentmemory://observation/obs_mxnqcda7_a7ffe024ca31
tags: ["environment variables", "API keys", ".env file", "commandrun"]
timestamp: 2026-12-14T20:33:16.351017+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 3
confidence: 0.9
---
# Summary

The user ran a grep command to inspect the ~/.hermes/.env file for exported API keys. This provides a list of available service integrations and credentials available in the local environment.

## Facts
- The file ~/.hermes/.env contains numerous API keys
- Identified keys: KILO, KILOCODE, BRAVE_SEARCH, BRAVE, REDMINE, GEMINI, OPENAI, BROWSER_USE, ABACUS, TYPESAFE, ELEVENLABS, SUBQ

## Concepts
- environment variables
- API keys
- .env file

## Files
- `~/.hermes/.env`

_Importance: 3 · Confidence: 0.9_
