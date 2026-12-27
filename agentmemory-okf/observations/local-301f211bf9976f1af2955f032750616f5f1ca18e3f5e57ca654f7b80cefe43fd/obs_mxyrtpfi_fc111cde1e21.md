---
type: discovery
title: Google Workspace skill metadata viewed
description: skill_view for google-workspace v1.2.0 by Nous Research
resource: agentmemory://observation/obs_mxyrtpfi_fc111cde1e21
tags: ["Google Workspace", "OAuth2", "Hermes skill", "gws CLI", "discovery"]
timestamp: 2026-12-22T14:00:12.798114+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 3
confidence: 1
---
# Summary

The agent invoked skill_view to inspect the google-workspace skill definition. The skill provides Gmail, Calendar, Drive, Docs, and Sheets access through Hermes-managed OAuth, with gws as the preferred backend and a Python client fallback. It includes non-interactive setup scripts and reference documents for Gmail search operators and daily brief procedures.

## Facts
- Tool: skill_view, skill name: google-workspace
- Version: 1.2.0, author: Nous Research, license: MIT
- Required credentials: google_token.json, google_client_secret.json
- Backend: gws CLI preferred, falls back to bundled Python client
- Related skill: himalaya for email-only Gmail access
- Scripts: scripts/setup.py, scripts/google_api.py; references: gmail-search-syntax.md, daily-brief.md

## Concepts
- Google Workspace
- OAuth2
- Hermes skill
- gws CLI

## Files
- `skills/productivity/google-workspace/scripts/setup.py`
- `skills/productivity/google-workspace/scripts/google_api.py`
- `skills/productivity/google-workspace/references/gmail-search-syntax.md`
- `skills/productivity/google-workspace/references/daily-brief.md`

_Importance: 3 · Confidence: 1_
