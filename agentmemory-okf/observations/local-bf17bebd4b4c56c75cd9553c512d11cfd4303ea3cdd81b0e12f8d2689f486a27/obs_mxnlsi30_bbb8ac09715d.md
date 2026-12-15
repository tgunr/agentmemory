---
type: discovery
title: Skill Discovery: google-workspace
description: Details on Google Workspace integration via gws CLI or Python
resource: agentmemory://observation/obs_mxnlsi30_bbb8ac09715d
tags: ["OAuth2", "Google Workspace API", "CLI wrapper", "Google Cloud Console", "himalaya skill", "discovery"]
timestamp: 2026-12-14T18:25:50.988552+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'google-workspace' skill documentation. This skill provides deep integration with Google services using OAuth2, but offers a lighter alternative (himalaya skill) for users who only need email access.

## Facts
- Skill name: google-workspace (version 1.2.0)
- Capabilities: Gmail, Calendar, Drive, Docs, Sheets, Contacts
- Backend: Prefers `gws` CLI; falls back to bundled Python client
- Required credentials: `google_token.json` and `google_client_secret.json`
- Setup requires `scripts/setup.py` and may need `hermes setup` if not importable
- Triage option: Use `himalaya` skill for Email-only access via App Passwords to avoid full OAuth setup

## Concepts
- OAuth2
- Google Workspace API
- CLI wrapper
- Google Cloud Console
- himalaya skill

## Files
- `${HERMES_HOME}/skills/productivity/google-workspace/scripts/setup.py`
- `${HERMES_HOME}/skills/productivity/google-workspace/scripts/google_api.py`

_Importance: 5 · Confidence: 1_
