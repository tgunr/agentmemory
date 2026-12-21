---
type: discovery
title: Google Workspace skill metadata viewed via skill_view
description: skill_view for google-workspace v1.2.0 by Nous Research
resource: agentmemory://observation/obs_mxuhji8y_4a0bed79739d
tags: ["Google Workspace skill", "OAuth2 setup", "Hermes agent", "gws CLI", "himalaya skill", "discovery"]
timestamp: 2026-12-19T14:01:16.066551+00:00
source: agentmemory
session_id: local-ffc0546e88bfa4e7a44a53234e358909c2a282ae0eead25fd090708212402375
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned metadata for the google-workspace skill, describing Hermes-managed OAuth access to Gmail, Calendar, Drive, Docs, and Sheets. It outlines a non-interactive setup requiring google_token.json and google_client_secret.json, with triage questions to determine which Google services the user needs and whether to use this skill or the himalaya skill for email-only access.

## Facts
- Skill name: google-workspace, version 1.2.0, author: Nous Research, license: MIT
- Supports Gmail, Calendar, Drive, Docs, Sheets via gws CLI or bundled Python client fallback
- Required credential files: google_token.json and google_client_secret.json
- Setup scripts: scripts/setup.py and scripts/google_api.py; setup is non-interactive and step-by-step
- References: references/gmail-search-syntax.md and references/daily-brief.md
- OAuth scopes can be narrowed with --services flag (e.g., email,calendar or calendar,drive,sheets,docs)
- Email-only users are directed to the himalaya skill instead (Gmail App Password, no Google Cloud project)
- Skill resides under skills/productivity/google-workspace/ within Hermes home

## Concepts
- Google Workspace skill
- OAuth2 setup
- Hermes agent
- gws CLI
- himalaya skill

## Files
- `skills/productivity/google-workspace/scripts/setup.py`
- `skills/productivity/google-workspace/scripts/google_api.py`
- `skills/productivity/google-workspace/references/gmail-search-syntax.md`
- `skills/productivity/google-workspace/references/daily-brief.md`

_Importance: 4 · Confidence: 1_
