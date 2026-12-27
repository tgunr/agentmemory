---
type: discovery
title: Google Workspace skill metadata retrieved via skill_view
description: skill_view call for productivity:google-workspace returned skill definition and setup guide
resource: agentmemory://observation/obs_my46v7p6_4b66b8e0d65b
tags: ["Google Workspace", "OAuth2", "Hermes skill", "gws CLI", "himalaya", "discovery"]
timestamp: 2026-12-26T09:00:08.250526+00:00
source: agentmemory
session_id: local-a045fdcc4cfb3a966609d0bdfcfd26eee003f921608076548abe57958c44118e
importance: 4
confidence: 1
---
# Summary

A skill_view tool call retrieved the full definition for the productivity:google-workspace skill, including OAuth2 setup instructions, credential requirements, service triage logic, and references to Gmail search syntax and daily brief procedures. This matters because it establishes how the agent should authenticate and route Google Workspace requests, including when to defer to the himalaya skill for email-only use cases.

## Facts
- Skill name: google-workspace, version 1.2.0, author: Nous Research, license: MIT
- Required credentials: google_token.json and google_client_secret.json
- Backend: prefers gws CLI, falls back to bundled Python client; scripts/setup.py and scripts/google_api.py provided
- Setup is non-interactive and step-by-step; run setup.py --check to verify AUTHENTICATED status
- Triage asks two questions: which Google services needed, and whether account uses Advanced Protection
- Email-only users should use himalaya skill with Gmail App Password instead; combined services use --services flag (e.g., email,calendar)
- Related skill: himalaya; references include references/gmail-search-syntax.md and references/daily-brief.md

## Concepts
- Google Workspace
- OAuth2
- Hermes skill
- gws CLI
- himalaya

## Files
- `skills/productivity/google-workspace/scripts/setup.py`
- `skills/productivity/google-workspace/scripts/google_api.py`
- `references/gmail-search-syntax.md`
- `references/daily-brief.md`

_Importance: 4 · Confidence: 1_
