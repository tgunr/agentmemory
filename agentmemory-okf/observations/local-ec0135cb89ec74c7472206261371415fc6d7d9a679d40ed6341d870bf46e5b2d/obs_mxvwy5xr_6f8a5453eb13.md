---
type: discovery
title: View google-workspace skill details
description: skill_view tool returned metadata and full content for the google-workspace skill
resource: agentmemory://observation/obs_mxvwy5xr_6f8a5453eb13
tags: ["Google Workspace API", "OAuth2 authentication", "Hermes skills", "gws CLI", "Google Workspace", "discovery"]
timestamp: 2026-12-20T14:00:20.365795+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 5
confidence: 1
---
# Summary

The skill_view tool was invoked for the google-workspace skill, returning its full manifest and documentation. The skill provides Gmail, Calendar, Drive, Sheets, and Docs access via OAuth2, with optional gws CLI backend or Python fallback. It details a non-interactive multi-step OAuth setup process and references helper documents for Gmail search syntax and daily brief procedures.

## Facts
- Skill name: google-workspace, version 1.2.0, author: Nous Research, license: MIT
- Platforms: linux, macos, windows; required credentials: google_token.json and google_client_secret.json
- Tags: Google, Gmail, Calendar, Drive, Sheets, Docs, Contacts, Email, OAuth; related skill: himalaya
- Uses gws CLI as execution backend when installed, falls back to bundled Python client
- Scripts: scripts/setup.py (OAuth2 setup), scripts/google_api.py (compatibility wrapper CLI)
- References: references/gmail-search-syntax.md and references/daily-brief.md
- Setup is non-interactive, step-by-step, supports --services flag for narrower OAuth scopes
- Skill path referenced: skills/productivity/google-workspace/

## Concepts
- Google Workspace API
- OAuth2 authentication
- Hermes skills
- gws CLI
- Google Workspace

## Files
- `skills/productivity/google-workspace/scripts/setup.py`
- `skills/productivity/google-workspace/scripts/google_api.py`
- `skills/productivity/google-workspace/references/gmail-search-syntax.md`
- `skills/productivity/google-workspace/references/daily-brief.md`

_Importance: 5 · Confidence: 1_
