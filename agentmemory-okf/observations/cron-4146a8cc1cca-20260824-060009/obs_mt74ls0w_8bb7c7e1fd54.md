---
type: discovery
title: Google Workspace skill documentation
description: Reviewing setup and architecture for productivity-tools
resource: agentmemory://observation/obs_mt74ls0w_8bb7c7e1fd54
tags: ["OAuth2 setup", "Google Workspace API", "CLI wrapper", "Service scopes", "Desktop OAuth client", "discovery"]
timestamp: 2026-08-24T11:01:35.643795+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260824_060009
importance: 5
confidence: 1
---
# Summary

I retrieved the documentation for the Google Workspace skill to understand its setup procedure and execution backend. This information is critical for guiding users through OAuth configuration or recommending the simpler 'himalaya' skill for basic email needs.

## Facts
- The skill uses a thin CLI wrapper and prefers a `gws` backend if installed, otherwise falls back to a bundled Python client.
- OAuth2 setup is managed via `scripts/setup.py`.
- The skill supports granular service scopes (email, calendar, drive, sheets, docs) via the `--services` flag.
- Users only needing email should use the `himalaya` skill (Gmail App Password) instead of this OAuth-based skill.
- Setup requires a Google Cloud OAuth 2.0 Desktop app client secret JSON file.

## Concepts
- OAuth2 setup
- Google Workspace API
- CLI wrapper
- Service scopes
- Desktop OAuth client

## Files
- `references/google-workspace.md`
- `scripts/setup.py`
- `scripts/google_api.py`
- `references/gmail-search-syntax.md`

_Importance: 5 · Confidence: 1_
