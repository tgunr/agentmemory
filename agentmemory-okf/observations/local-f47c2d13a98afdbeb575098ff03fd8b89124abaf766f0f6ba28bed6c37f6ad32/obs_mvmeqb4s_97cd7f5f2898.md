---
type: discovery
title: Google Workspace Skill Documentation
description: Reference for productivity-tools skill setup and usage
resource: agentmemory://observation/obs_mvmeqb4s_97cd7f5f2898
tags: ["OAuth2 setup", "Google Workspace API", "CLI wrapper", "service scopes", "productivity-tools", "discovery"]
timestamp: 2026-10-24T13:01:00.503806+00:00
source: agentmemory
session_id: local-f47c2d13a98afdbeb575098ff03fd8b89124abaf766f0f6ba28bed6c37f6ad32
importance: 5
confidence: 1
---
# Summary

Discovered the documentation for the Google Workspace skill. It outlines a multi-step non-interactive setup process involving OAuth2 client secrets and provides guidance on triaging user needs between this skill and the lighter 'himalaya' skill.

## Facts
- Skill uses `gws` CLI if available, otherwise falls back to bundled Python client.
- Setup requires OAuth2 credentials (Desktop app type) via Google Cloud Console.
- Supports granular service scopes: email, calendar, drive, sheets, docs, and people.
- Alternative for email-only users: `himalaya` skill using Gmail App Passwords.
- `scripts/setup.py` manages the non-interactive OAuth2 setup process.

## Concepts
- OAuth2 setup
- Google Workspace API
- CLI wrapper
- service scopes
- productivity-tools

## Files
- `references/google-workspace.md`
- `scripts/setup.py`
- `scripts/google_api.py`
- `references/gmail-search-syntax.md`

_Importance: 5 · Confidence: 1_
