---
type: CommandRun
title: Inspect Hermes system prompt config in state.db
description: Terminal query of ~/.hermes/state.db to read the latest system_prompts JSON (version, tool count, schema)
resource: agentmemory://observation/obs_mxz2e7a9_106fca38dcb5
tags: ["SQLite state.db", "system_prompts table", "agent configuration", "tool registry / function schema", "Browser Use CLI", "commandrun"]
timestamp: 2026-12-22T18:56:05.217931+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 2
confidence: 1
---
# Summary

The agent inspected its own system prompt/config stored in the Hermes state database to understand the available tool registry and schema. This reveals the agent runtime version (1.0.8), 41 tools including browser_exec, and the tool function-calling format. Useful for understanding available capabilities and agent configuration structure.

## Facts
- Command ran in ~/.hermes using python3 sqlite3 against state.db, selecting the latest row from system_prompts (ORDER BY rowid DESC LIMIT 1) and parsing its prompt JSON.
- Parsed JSON keys: ['version', 'tools', 'delegation_backend']; version is 1.0.8 and there are 41 tools defined.
- Each tool entry uses the schema {"type": "function", "function": {"name", "description", ...}}; the first tool is browser_exec (Browser Use CLI), whose description says code runs as full Python with stdlib available and print(...) returns data to the user, with the browser session/workspace persisting across calls.
- Exit code 0, no error; the heredoc script was auto-approved via a previously saved user "always" approval.

## Concepts
- SQLite state.db
- system_prompts table
- agent configuration
- tool registry / function schema
- Browser Use CLI

## Files
- `~/.hermes/state.db`

_Importance: 2 · Confidence: 1_
