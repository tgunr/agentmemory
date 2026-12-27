---
type: discovery
title: Google plugin and skill layout discovered; gws CLI absent
description: Exploratory shell probe of Hermes Google integration environment
resource: agentmemory://observation/obs_mxym25wr_83e5075e01ed
tags: ["Google plugin", "Google Workspace skill", "account store", "discovery"]
timestamp: 2026-12-22T11:18:49.707798+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

Explored the local Hermes environment to understand available Google integration assets. Found the installed Google plugin and a productivity/google-workspace skill, but no saved account store and no gws CLI, indicating Google operations likely go through the plugin rather than a standalone CLI.

## Facts
- Google plugin installed at ~/.hermes/plugins/google/ with account_auth.py, account_client.py, account.py, account_store.py, api_key.py, client.py, dpop.py, error_policy.py, interactions.py, long_decode.py, native_adapter.py, plugin.yaml, README.md, schema.py, usage.py, and tests/
- No google_accounts.json file found under ~/.hermes (maxdepth 4)
- Google Workspace skill present at ~/.hermes/skills/productivity/google-workspace/ containing references/, scripts/, SKILL.md
- gws command not found (no CLI binary on PATH)

## Concepts
- Google plugin
- Google Workspace skill
- account store

## Files
- `~/.hermes/plugins/google/plugin.yaml`
- `~/.hermes/skills/productivity/google-workspace/SKILL.md`

_Importance: 3 · Confidence: 1_
