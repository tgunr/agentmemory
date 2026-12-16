---
type: discovery
title: Google Workspace Skill Documentation
description: Reference for productivity-tools skill setup and usage
resource: agentmemory://observation/obs_mw6h0erz_7dc7d50ac434
tags: ["OAuth2 setup", "Google Workspace API", "Google Cloud Console", "Desktop app credentials", "Gmail App Passwords", "discovery"]
timestamp: 2026-11-07T14:00:14.538986+00:00
source: agentmemory
session_id: local-1b7166da4a86c4b067c2593ddd740dfc4816cd29cc53ac4dc5aaa95822caa66f
importance: 5
confidence: 1
---
# Summary

The user retrieved documentation for the Google Workspace skill. This document outlines the two-step triage process (service selection and Advanced Protection check) and the manual OAuth credential creation process required for setup.

## Facts
- Skill supports Gmail, Calendar, Drive, Contacts, Sheets, and Docs.
- Execution backend: prefers `gws` CLI if installed, otherwise uses bundled Python client.
- Setup requires OAuth2 credentials via a Google Cloud Desktop app client ID.
- Alternative: Use `himalaya` skill for email-only access via App Passwords to avoid Google Cloud project setup.
- Setup script: `scripts/setup.py`.
- Compatibility wrapper: `scripts/google_api.py`.

## Concepts
- OAuth2 setup
- Google Workspace API
- Google Cloud Console
- Desktop app credentials
- Gmail App Passwords

## Files
- `references/google-workspace.md`
- `references/gmail-search-syntax.md`
- `scripts/setup.py`
- `scripts/google_api.py`

_Importance: 5 · Confidence: 1_
