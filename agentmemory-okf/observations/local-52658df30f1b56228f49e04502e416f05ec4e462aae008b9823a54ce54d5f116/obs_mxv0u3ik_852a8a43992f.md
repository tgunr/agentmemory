---
type: discovery
title: Viewed google-workspace skill documentation
description: skill_view retrieved skill definition for google-workspace v1.2.0
resource: agentmemory://observation/obs_mxv0u3ik_852a8a43992f
tags: ["Google Workspace skill", "OAuth2 setup", "Hermes skill", "gws CLI", "discovery"]
timestamp: 2026-12-19T23:01:22.892311+00:00
source: agentmemory
session_id: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the google-workspace skill definition. The skill provides Gmail, Calendar, Drive, Docs, Sheets, and Contacts access via the gws CLI or a bundled Python client, with OAuth2 setup scripts and reference documents included.

## Facts
- Skill name: google-workspace, version 1.2.0, author: Nous Research, license: MIT
- Platforms: linux, macos, windows; required credentials: google_token.json, google_client_secret.json
- Scripts: scripts/setup.py (OAuth2 setup), scripts/google_api.py (compatibility wrapper CLI)
- References: references/gmail-search-syntax.md, references/daily-brief.md; related skill: himalaya
- Tool call status: ok, duration 285ms, no error

## Concepts
- Google Workspace skill
- OAuth2 setup
- Hermes skill
- gws CLI

## Files
- `skills/productivity/google-workspace/scripts/setup.py`
- `skills/productivity/google-workspace/scripts/google_api.py`
- `skills/productivity/google-workspace/references/gmail-search-syntax.md`
- `skills/productivity/google-workspace/references/daily-brief.md`

_Importance: 4 · Confidence: 1_
