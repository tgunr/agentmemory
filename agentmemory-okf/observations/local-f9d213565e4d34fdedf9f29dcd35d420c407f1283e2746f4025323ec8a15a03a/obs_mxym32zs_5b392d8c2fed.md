---
type: FileRead
title: Read google-workspace SKILL.md
description: Loaded skill documentation for Google Workspace integration
resource: agentmemory://observation/obs_mxym32zs_5b392d8c2fed
tags: ["Google Workspace OAuth", "gws CLI", "skill setup triage", "himalaya email skill", "fileread"]
timestamp: 2026-12-22T11:19:32.584489+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

Read the google-workspace skill documentation to understand its setup flow, services, and credential requirements. The skill supports Gmail/Calendar/Drive/Sheets/Docs/Contacts via gws CLI with a Python fallback, and guides triage between himalaya (email-only) and scoped OAuth services. Full content was truncated beyond 12000 characters.

## Facts
- File: /home/davec/.hermes/skills/productivity/google-workspace/SKILL.md
- Skill: google-workspace v1.2.0 by Nous Research (MIT), platforms linux/macos/windows
- Provides Gmail, Calendar, Drive, Contacts, Sheets, Docs via gws CLI or bundled Python client
- Required credential files: google_token.json and google_client_secret.json
- Scripts: setup.py (OAuth2 setup), google_api.py (compatibility wrapper CLI preferring gws)
- References: references/gmail-search-syntax.md, references/daily-brief.md
- Setup is non-interactive; --check prints AUTHENTICATED when already configured
- --install-deps syncs Hermes' Google extra; restart Hermes then rerun OAuth
- Triage: email only → use himalaya skill; email+calendar → --services email,calendar; narrower sets for calendar/drive/sheets/docs; full workspace → continue
- Related skill: himalaya
- Output truncated at 12000 chars

## Concepts
- Google Workspace OAuth
- gws CLI
- skill setup triage
- himalaya email skill

## Files
- `/home/davec/.hermes/skills/productivity/google-workspace/SKILL.md`

_Importance: 3 · Confidence: 1_
