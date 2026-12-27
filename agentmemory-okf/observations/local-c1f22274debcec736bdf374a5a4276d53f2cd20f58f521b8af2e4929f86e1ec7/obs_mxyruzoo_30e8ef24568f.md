---
type: discovery
title: Viewed google-workspace skill metadata
description: Hermes agent skill discovery via skill_view tool
resource: agentmemory://observation/obs_mxyruzoo_30e8ef24568f
tags: ["google-workspace", "Hermes agent", "OAuth2", "gws CLI", "skill metadata", "discovery"]
timestamp: 2026-12-22T14:01:12.744286+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 3
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the google-workspace skill definition, which provides Gmail, Calendar, Drive, Docs, and Sheets access through Hermes-managed OAuth. The skill supports selective service scopes during setup and includes non-interactive OAuth configuration plus a Python compatibility wrapper.

## Facts
- Tool: skill_view with name google-workspace, status ok, duration 1211ms
- Skill name: google-workspace, version 1.2.0, author: Nous Research, license: MIT
- Platforms: linux, macos, windows
- Required credential files: google_token.json and google_client_secret.json
- Execution backend: gws CLI preferred, falls back to bundled Python client
- Scripts: scripts/setup.py (OAuth2 setup), scripts/google_api.py (compatibility wrapper CLI)
- References: references/gmail-search-syntax.md, references/daily-brief.md
- Related skill: himalaya
- Tags: Google, Gmail, Calendar, Drive, Sheets, Docs, Contacts, Email, OAuth

## Concepts
- google-workspace
- Hermes agent
- OAuth2
- gws CLI
- skill metadata

## Files
- `skills/productivity/google-workspace/scripts/setup.py`
- `skills/productivity/google-workspace/scripts/google_api.py`
- `skills/productivity/google-workspace/references/gmail-search-syntax.md`
- `skills/productivity/google-workspace/references/daily-brief.md`

_Importance: 3 · Confidence: 1_
