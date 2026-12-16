---
type: discovery
title: Review Google Workspace Skill Documentation
description: Examining references/google-workspace.md for setup and usage
resource: agentmemory://observation/obs_mwz1u3kf_fbc61d50895e
tags: ["Google Workspace OAuth", "OAuth2 setup", "Hermes-managed OAuth", "CLI wrapper", "Google API fallback", "discovery"]
timestamp: 2026-11-27T14:00:44.943154+00:00
source: agentmemory
session_id: local-804da977aa83d82cb2cac8074a642fe4b4229c693e6e296375202c62adaa4088
importance: 5
confidence: 1
---
# Summary

The agent inspected the documentation for the productivity-tools skill. This reveals the architectural dependence on Google Cloud OAuth, the fallback mechanisms between `gws` and Python, and the decision logic for users needing only email services.

## Facts
- The skill supports Gmail, Calendar, Drive, Contacts, Sheets, and Docs via OAuth or a thin CLI wrapper.
- It uses `gws` as a preferred execution backend if installed; otherwise, it falls back to a Python client.
- Setup involves a non-interactive `scripts/setup.py` for OAuth2 authorization.
- Users requiring only email can use the `himalaya` skill instead of this one for simpler setup via App Passwords.
- Setup requires creating a Google Cloud Project, enabling specific APIs, and configuring an OAuth 2.0 Desktop app client.

## Concepts
- Google Workspace OAuth
- OAuth2 setup
- Hermes-managed OAuth
- CLI wrapper
- Google API fallback

## Files
- `references/google-workspace.md`
- `scripts/setup.py`
- `scripts/google_api.py`
- `references/gmail-search-syntax.md`

_Importance: 5 · Confidence: 1_
