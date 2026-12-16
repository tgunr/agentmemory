---
type: FileRead
title: Read Google Workspace Skill Documentation
description: Reviewing setup and integration details for productivity-tools
resource: agentmemory://observation/obs_mwkrf3sh_8152d591e496
tags: ["OAuth2 setup", "Google Workspace API", "Desktop OAuth client", "service scopes", "productivity-tools", "fileread"]
timestamp: 2026-11-17T14:00:22.762802+00:00
source: agentmemory
session_id: local-7d46890c4efafe04f8a45cc6c8d53951812b69f5157cd35561c8c96bce494db5
importance: 5
confidence: 1
---
# Summary

The user accessed the documentation for the Google Workspace skill. This provides the necessary context for configuring OAuth2, choosing between the `himalaya` or Google Workspace skills, and handling user-specific security constraints like Advanced Protection.

## Facts
- The skill uses a thin CLI wrapper and supports both a `gws` backend and a bundled Python client.
- OAuth2 setup is managed via `scripts/setup.py` and requires a Google Cloud Desktop OAuth client JSON file.
- Users needing only email can use the `himalaya` skill instead to avoid full OAuth complexity.
- Setup involves a triage process regarding required services (email, calendar, drive, sheets, docs) and Advanced Protection status.
- Required APIs: Gmail, Google Calendar, Google Drive, Google Sheets, Google Docs, and People API.

## Concepts
- OAuth2 setup
- Google Workspace API
- Desktop OAuth client
- service scopes
- productivity-tools

## Files
- `references/google-workspace.md`
- `scripts/setup.py`
- `scripts/google_api.py`
- `references/gmail-search-syntax.md`

_Importance: 5 · Confidence: 1_
