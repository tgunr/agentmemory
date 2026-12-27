---
type: CommandRun
title: Inspected kilo auth.json providers and config files
description: Check timestamps and list OAuth/API credentials in auth.json
resource: agentmemory://observation/obs_mudz8tqk_e3501ca46dc2
tags: ["OAuth token management", "API key configuration", "kilo auth", "commandrun"]
timestamp: 2026-09-23T10:45:38.826996+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

A shell loop checked existence/modification times of four kilo config/auth paths, then a Python snippet parsed auth.json to list each provider's type, OAuth expiry, and masked access/key prefix. This reveals credential state for kilo and third-party LLM providers.

## Facts
- auth.json exists at /Users/davec/.local/share/kilo/auth.json, modified Aug 19 09:34
- kilo.jsonc at /Users/davec/.config/kilo/kilo.jsonc, modified Aug 19 07:13
- kilo.json at /Users/davec/.config/kilo/kilo.json, modified Aug 19 09:32
- kilo.json at /Users/davec/.kilo/kilo.json, modified Jul 26 11:03
- auth.json contains 4 providers: kilo (oauth, expires 2027-08-19, access starts eyJhbGciOi...), openai-compatible (api key s2_6d05b68...), mlx (api key none), rapidmlx (api key none)

## Concepts
- OAuth token management
- API key configuration
- kilo auth

## Files
- `/Users/davec/.local/share/kilo/auth.json`
- `/Users/davec/.config/kilo/kilo.jsonc`
- `/Users/davec/.config/kilo/kilo.json`
- `/Users/davec/.kilo/kilo.json`

_Importance: 5 · Confidence: 1_
