---
type: discovery
title: google-workspace skill viewed
description: Skill documentation for Gmail, Calendar, Drive, Docs, Sheets via gws CLI or Python
resource: agentmemory://observation/obs_my0qlbly_21e777f3b439
tags: ["Google Workspace", "OAuth2", "gws CLI", "skill discovery", "discovery"]
timestamp: 2026-12-23T23:01:14.374161+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 4
confidence: 1
---
# Summary

The google-workspace skill provides Gmail, Calendar, Drive, Contacts, Sheets, and Docs access through Hermes-managed OAuth and a thin CLI wrapper. It prefers the gws CLI backend when available and falls back to the bundled Python client, with setup.py handling OAuth2 authorization and google_api.py serving as the compatibility wrapper.

## Facts
- Skill name: google-workspace, version 1.2.0, author Nous Research, license MIT
- Platforms: linux, macos, windows
- Required credentials: google_token.json and google_client_secret.json
- Tags: Google, Gmail, Calendar, Drive, Sheets, Docs, Contacts, Email, OAuth
- Related skill: himalaya (email-only alternative)
- References: gmail-search-syntax.md, daily-brief.md
- Scripts: setup.py (OAuth2 setup), google_api.py (compatibility wrapper CLI)
- Prefers gws CLI when installed, falls back to bundled Python client
- First-time setup is non-interactive, driven step by step

## Concepts
- Google Workspace
- OAuth2
- gws CLI
- skill discovery

## Files
- `skills/productivity/google-workspace/scripts/setup.py`
- `skills/productivity/google-workspace/scripts/google_api.py`

_Importance: 4 · Confidence: 1_
