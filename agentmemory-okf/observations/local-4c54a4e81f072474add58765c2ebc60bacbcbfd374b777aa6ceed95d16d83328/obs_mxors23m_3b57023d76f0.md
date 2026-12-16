---
type: discovery
title: Skill Discovery: google-workspace
description: Detailed capabilities and setup instructions for Google Workspace integration
resource: agentmemory://observation/obs_mxors23m_3b57023d76f0
tags: ["Google OAuth2", "CLI wrapper", "scoped authentication", "Google Workspace", "gws CLI", "discovery"]
timestamp: 2026-12-15T14:01:14.146202+00:00
source: agentmemory
session_id: local-4c54a4e81f072474add58765c2ebc60bacbcbfd374b777aa6ceed95d16d83328
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'google-workspace' skill, which provides deep integration with Google services. The documentation outlines specific setup procedures, credential requirements, and a triage process to decide between this skill or the lighter 'himalaya' skill based on user needs.

## Facts
- Supports Gmail, Calendar, Drive, Docs, Sheets, and Contacts via gws CLI or Python fallback.
- Requires google_token.json and google_client_secret.json for OAuth2.
- Provides a 'himalaya' alternative for email-only access using Gmail App Passwords.
- Setup involves a non-interactive script: scripts/setup.py.
- Supports scoped authentication via --services flag (e.g., email,calendar).

## Concepts
- Google OAuth2
- CLI wrapper
- scoped authentication
- Google Workspace
- gws CLI

## Files
- `${HERMES_HOME}/skills/productivity/google-workspace/scripts/setup.py`
- `${HERMES_HOME}/skills/productivity/google-workspace/scripts/google_api.py`
- `google_token.json`
- `google_client_secret.json`

_Importance: 5 · Confidence: 1_
