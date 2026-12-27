---
type: Search
title: Google Workspace setup scopes and account store inspection
description: Grep of setup.py and account_store.py for SCOPES/youtube/accounts
resource: agentmemory://observation/obs_mxym3d3j_efa765a95d97
tags: ["Google OAuth scopes", "partial scope grants", "Google Workspace", "YouTube API", "credential store", "search"]
timestamp: 2026-12-22T11:19:45.679206+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

Investigated Google Workspace OAuth scope handling to understand YouTube availability. The setup script requests a fixed SCOPES list, supports partial consent, and stores only actually granted scopes; account_store persists those per account. No YouTube-specific scopes or references exist in setup.py or google_api.py, so YouTube upload is not currently covered by this skill's scope set.

## Facts
- setup.py defines SCOPES at line 50 and uses it throughout the OAuth flow (lines 305, 345, 363-376, 395)
- Token refresh deliberately omits scopes to avoid invalid_scope errors on partial grants (lines 161-163)
- Partial scope grants are accepted; missing scopes are computed and reported (lines 172-175, 190-193, 373-376)
- Actually granted scopes are extracted from creds.granted_scopes or callback URL and stored in token payload (lines 363-368)
- account_store persists granted_scopes per entry to google_accounts.json under ~/.config/hermes/credentials or $HERMES_HOME/credentials
- No youtube/youtubeupload/youtube.force references found in setup.py or google_api.py

## Concepts
- Google OAuth scopes
- partial scope grants
- Google Workspace
- YouTube API
- credential store

## Files
- `~/.hermes/skills/productivity/google-workspace/scripts/setup.py`
- `~/.hermes/skills/productivity/google-workspace/scripts/google_api.py`
- `~/.hermes/plugins/google/account_store.py`

_Importance: 5 · Confidence: 1_
