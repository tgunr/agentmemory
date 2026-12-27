---
type: Search
title: Search hermes-agent for web password configuration
description: Investigated where web server credentials are defined and stored
resource: agentmemory://observation/obs_my1ycvln_9367f877ad16
tags: ["web server authentication", "basic auth credentials", "hermes-agent config", "search"]
timestamp: 2026-12-24T19:26:23.483957+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

Searched the hermes-agent codebase and shell history to locate web server password configuration. Credentials are validated in web_server.py via basic-auth dict fields (username plus password_hash or password), while config_defaults.py sets password=False for web_search tooling. No per-profile config.yaml credential entries were found.

## Facts
- hermes-agent located at /home/davec/.hermes/hermes-agent
- hermes_cli/config_defaults.py line 2821 contains tools=["web_search"], password=False
- hermes_cli/web_server.py line 1004 defines has_creds = bool(ba.get("username")) and bool(ba.get("password_hash") or ba.get("password"))
- Grep for 'web.*password|password.*web' in web_server.py returned no matches
- Shell history search found a prior 'cd webapp/' entry; no direct hermes web password commands surfaced
- No username/password_hash entries found under /home/davec/.hermes/profiles/*/config.yaml

## Concepts
- web server authentication
- basic auth credentials
- hermes-agent config

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_server.py`

_Importance: 4 · Confidence: 1_
