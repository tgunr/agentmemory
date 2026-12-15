---
type: discovery
title: Google Workspace Skill Documentation
description: Reviewing productivity-tools integration details
resource: agentmemory://observation/obs_mvzbu6x1_9a17cbc44ae2
tags: ["OAuth2", "Google Workspace API", "Desktop OAuth client", "Gmail App Password", "Google Cloud Console", "discovery"]
timestamp: 2026-11-02T14:01:03.103888+00:00
source: agentmemory
session_id: local-b2dcb2f537fa00bc626b3d85c154de6590c84951127b801d9e48c0c3cf23a913
importance: 5
confidence: 1
---
# Summary

Retrieved documentation for the Google Workspace skill. It outlines the distinction between this OAuth-based skill and the simpler 'himalaya' skill, providing a step-by-step triage and setup guide for users.

## Facts
- Skill uses `gws` CLI if available, otherwise falls back to a bundled Python client.
- Setup involves OAuth2 via `scripts/setup.py`.
- Users can choose between this skill (OAuth) or the `himalaya` skill (Gmail App Password) based on service needs.
- Requires Google Cloud Project with specific APIs enabled: Gmail, Calendar, Drive, Sheets, Docs, and People.
- Setup process is non-interactive and requires a Desktop OAuth client JSON file.

## Concepts
- OAuth2
- Google Workspace API
- Desktop OAuth client
- Gmail App Password
- Google Cloud Console

## Files
- `references/google-workspace.md`
- `scripts/setup.py`
- `scripts/google_api.py`
- `references/gmail-search-syntax.md`

_Importance: 5 · Confidence: 1_
