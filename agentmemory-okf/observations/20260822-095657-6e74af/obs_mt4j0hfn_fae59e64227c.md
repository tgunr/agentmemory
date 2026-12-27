---
type: FileRead
title: Read am.py: AgentMemory CLI front-end for Hermes
description: Python stdlib-only script exposing /am slash commands against a local AgentMemory HTTP service
resource: agentmemory://observation/obs_mt4j0hfn_fae59e64227c
tags: ["AgentMemory CLI", "HTTP bearer token auth", "launchd service", "Python stdlib urllib", "Hermes quick_commands slash command integration", "conversation search and recall", "fileread"]
timestamp: 2026-08-22T15:21:37.854451+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 2
confidence: 1
---
# Summary

The script is a command-line wrapper around a local AgentMemory instance so Hermes quick_commands can wire an /am slash command for searching past Kilo and Hermes conversations. It handles bearer auth by parsing the env file and performs HTTP calls via urllib with concise error handling. The remaining subcommand bodies were cut off in the output.

## Facts
- File path: /Users/davec/.hermes/scripts/am.py, a Python 3 script using only the standard library (argparse, json, os, sys, urllib.request, urllib.error).
- AM service endpoint is http://localhost:3111, run by the com.github.agentmemory launchd service.
- Subcommands: search (query plus optional --limit and --source kilo|hermes), status, remember (free-form note tagged source:hermes), recall (alias for search), and grep (dump a full past conversation by session id, e.g. Kilo task UUID or Hermes session id).
- Authentication uses a Bearer token read by load_secret from the LAST AGENTMEMORY_SECRET= line in ~/.agentmemory/.env (the file may contain a placeholder line earlier), falling back to the AGENTMEMORY_SECRET environment variable.
- Helpers: _post/_get build JSON requests with Authorization and Content-Type headers and a 30-second timeout; _as_text joins AM facts when they arrive as a list instead of a string; _snippet normalizes whitespace and truncates to 240 chars with an ellipsis.
- Search posts a JSON payload with query, limit, and optional concepts to /agentmemory/search; HTTP errors print "AM search HTTP CODE: body" truncated to 300 chars, and any failure exits 1, with usage errors exiting 2.
- The file content was truncated in the observation after line ~106, so the status/remember/grep implementations were not visible.

## Concepts
- AgentMemory CLI
- HTTP bearer token auth
- launchd service
- Python stdlib urllib
- Hermes quick_commands slash command integration
- conversation search and recall

## Files
- `/Users/davec/.hermes/scripts/am.py`
- `/Users/davec/.agentmemory/.env`

_Importance: 2 · Confidence: 1_
