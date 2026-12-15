---
type: discovery
title: Skill Discovery: google-workspace
description: Details for Google Workspace integration via gws CLI or Python
resource: agentmemory://observation/obs_mxnlv8tt_c1996c02d3ed
tags: ["Google Workspace API", "OAuth2 authentication", "gws CLI", "service scopes", "Gmail App Passwords", "discovery"]
timestamp: 2026-12-14T18:27:58.961790+00:00
source: agentmemory
session_id: local-f7f8566778c4dcab6a676f8fefd9757895813f0c135e9e4b11cccd424c889d60
importance: 5
confidence: 1
---
# Summary

Discovered the specification for the google-workspace skill. The skill provides broad Google ecosystem access via OAuth2 and can be configured for specific service scopes (email, calendar, etc.) to minimize permission requirements.

## Facts
- Skill name: google-workspace (version 1.2.0)
- Supports Gmail, Calendar, Drive, Docs, Sheets, and Contacts
- Requires google_token.json and google_client_secret.json for OAuth2
- Uses gws CLI as primary backend, falls back to bundled Python client
- Alternative for email-only: 'himalaya' skill using Gmail App Passwords
- Setup script location: scripts/setup.py
- Compatibility wrapper: scripts/google_api.py

## Concepts
- Google Workspace API
- OAuth2 authentication
- gws CLI
- service scopes
- Gmail App Passwords

## Files
- `scripts/setup.py`
- `scripts/google_api.py`
- `google_token.json`
- `google_client_secret.json`

_Importance: 5 · Confidence: 1_
