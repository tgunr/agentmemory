---
type: Observation
title: Google Workspace skill documentation retrieved
description: skill_view call for google-workspace returned skill metadata, setup instructions, and scripts
resource: agentmemory://observation/obs_my261dhu_77446e22b3fe
tags: ["Google Workspace skill", "Hermes agent skills", "OAuth2 setup", "gws CLI", "himalaya", "observation"]
timestamp: 2026-12-24T23:01:23.730492+00:00
source: agentmemory
session_id: local-c4391932ae1fb985b5c047d928b98e8a8ad4dd953cf5c1573273bf6eef3e7657
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view to inspect the google-workspace skill, which returned full documentation including OAuth setup flow, credential files, bundled scripts, and references. This matters because it defines how Hermes integrates with Gmail, Calendar, Drive, Sheets, and Docs via gws CLI or a Python fallback, and reveals the himalaya alternative for email-only use cases.

## Facts
- Tool: skill_view, input name: google-workspace, status ok, duration 952ms
- Skill version 1.2.0, author Nous Research, license MIT, platforms linux/macos/windows
- Required credentials: google_token.json and google_client_secret.json
- Scripts: scripts/setup.py (OAuth2 setup), scripts/google_api.py (compatibility wrapper CLI preferring gws)
- References: references/gmail-search-syntax.md, references/daily-brief.md
- Related skill: himalaya (for email-only setups using Gmail App Password)
- Setup script path: ${HERMES_HOME:-$HOME/.hermes}/skills/productivity/google-workspace/scripts/setup.py
- Setup is non-interactive; supports --services flag to narrow OAuth scopes (email,calendar or calendar,drive,sheets,docs or all)

## Concepts
- Google Workspace skill
- Hermes agent skills
- OAuth2 setup
- gws CLI
- himalaya

## Files
- `skills/productivity/google-workspace/scripts/setup.py`
- `skills/productivity/google-workspace/scripts/google_api.py`
- `skills/productivity/google-workspace/references/gmail-search-syntax.md`
- `skills/productivity/google-workspace/references/daily-brief.md`

_Importance: 4 · Confidence: 1_
