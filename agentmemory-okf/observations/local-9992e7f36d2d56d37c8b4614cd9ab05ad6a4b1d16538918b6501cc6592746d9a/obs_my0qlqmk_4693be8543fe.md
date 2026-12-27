---
type: CommandRun
title: Google Workspace skill check: scripts present but not authenticated
description: Checked google-workspace skill setup status
resource: agentmemory://observation/obs_my0qlqmk_4693be8543fe
tags: ["Google Workspace authentication", "OAuth token setup", "commandrun"]
timestamp: 2026-12-23T23:01:33.836823+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 4
confidence: 1
---
# Summary

The google-workspace skill has its scripts installed and functional, but the user is not authenticated — no token exists at the expected path. Any Google Workspace operations would require running the auth setup flow first.

## Facts
- Scripts found: google_api.py, gws_bridge.py, _hermes_home.py, setup.py in ~/.hermes/skills/productivity/google-workspace/scripts/
- setup.py --check returned NOT_AUTHENTICATED: No token at /home/davec/.hermes/google_token.json
- Exit code 0; no error

## Concepts
- Google Workspace authentication
- OAuth token setup

## Files
- `~/.hermes/skills/productivity/google-workspace/scripts/setup.py`
- `~/.hermes/skills/productivity/google-workspace/scripts/google_api.py`
- `~/.hermes/google_token.json`

_Importance: 4 · Confidence: 1_
