---
type: Observation
title: Google Workspace skill viewed via skill_view
description: Tool call returned skill definition for google-workspace v1.2.0
resource: agentmemory://observation/obs_mxxcdts2_fe1d96fc3880
tags: ["Google Workspace skill", "OAuth2 setup", "Hermes skills", "gws CLI", "observation"]
timestamp: 2026-12-21T14:00:11.522296+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 4
confidence: 1
---
# Summary

The google-workspace skill definition was retrieved through a skill_view tool call. It provides OAuth2-managed access to Gmail, Calendar, Drive, Docs, Sheets, and Contacts via the gws CLI or a Python fallback, including setup scripts and reference documentation for Gmail search and daily brief procedures.

## Facts
- Skill name: google-workspace, version: 1.2.0, author: Nous Research, license: MIT
- Platforms: linux, macos, windows; tags include Google, Gmail, Calendar, Drive, Sheets, Docs, Contacts, Email, OAuth
- Required credential files: google_token.json and google_client_secret.json
- Backend prefers gws CLI; falls back to bundled Python client implementation
- Scripts: scripts/setup.py (OAuth2 setup), scripts/google_api.py (compatibility wrapper CLI)
- References: references/gmail-search-syntax.md, references/daily-brief.md
- Task ID: cron:a9b330e497a5:bbae22f4e2a140f19def2ee6d09a9e67; duration 70ms; status ok

## Concepts
- Google Workspace skill
- OAuth2 setup
- Hermes skills
- gws CLI

## Files
- `skills/productivity/google-workspace/scripts/setup.py`
- `skills/productivity/google-workspace/scripts/google_api.py`
- `skills/productivity/google-workspace/references/gmail-search-syntax.md`
- `skills/productivity/google-workspace/references/daily-brief.md`

_Importance: 4 · Confidence: 1_
