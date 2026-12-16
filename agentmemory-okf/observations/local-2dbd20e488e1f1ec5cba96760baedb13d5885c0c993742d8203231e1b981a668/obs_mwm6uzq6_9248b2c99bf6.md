---
type: discovery
title: Google Workspace Skill Documentation
description: Overview of productivity-tools skill setup and usage
resource: agentmemory://observation/obs_mwm6uzq6_9248b2c99bf6
tags: ["OAuth2 setup", "Google Workspace API", "CLI wrapper", "service scoping", "Google Cloud Console", "discovery"]
timestamp: 2026-11-18T14:00:24.408003+00:00
source: agentmemory
session_id: local-2dbd20e488e1f1ec5cba96760baedb13d5885c0c993742d8203231e1b981a668
importance: 5
confidence: 1
---
# Summary

Retrieved documentation for the Google Workspace productivity skill. It details the dual-path approach (himalaya vs. google-workspace), OAuth credential requirements, and specific triage questions for users regarding service needs and Advanced Protection.

## Facts
- The skill uses a thin CLI wrapper and supports both a 'gws' backend and a bundled Python client.
- Setup requires Google Cloud OAuth 2.0 credentials for a Desktop app.
- Users needing only email can use the 'himalaya' skill via Gmail App Passwords instead of full OAuth.
- Auth setup is non-interactive and supports service scoping via the --services flag.
- Setup script location: ${HERMES_HOME:-$HOME/.hermes}/skills/productivity/google-workspace/scripts/setup.py

## Concepts
- OAuth2 setup
- Google Workspace API
- CLI wrapper
- service scoping
- Google Cloud Console

## Files
- `references/google-workspace.md`
- `scripts/setup.py`
- `scripts/google_api.py`
- `references/gmail-search-syntax.md`

_Importance: 5 · Confidence: 1_
