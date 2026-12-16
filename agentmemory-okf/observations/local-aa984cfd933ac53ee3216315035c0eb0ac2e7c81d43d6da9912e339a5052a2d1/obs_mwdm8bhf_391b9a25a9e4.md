---
type: FileRead
title: Read Google Workspace Skill Reference
description: Reviewing documentation for productivity-tools skill
resource: agentmemory://observation/obs_mwdm8bhf_391b9a25a9e4
tags: ["OAuth2 setup", "Google Workspace API", "CLI wrapper", "service scopes", "Google Cloud Console", "fileread"]
timestamp: 2026-11-12T14:00:44.815944+00:00
source: agentmemory
session_id: local-aa984cfd933ac53ee3216315035c0eb0ac2e7c81d43d6da9912e339a5052a2d1
importance: 4
confidence: 1
---
# Summary

The user retrieved the documentation for the Google Workspace productivity skill. This document outlines the setup process, triage logic for minimizing OAuth scopes, and the distinction between this skill and the 'himalaya' skill.

## Facts
- The skill uses a thin CLI wrapper and supports Hermes-managed OAuth.
- Prefers 'gws' execution backend if installed; otherwise falls back to Python client.
- Setup is non-interactive and requires two triage questions regarding service needs and Advanced Protection status.
- Alternative 'himalaya' skill exists for email-only needs via App Passwords.
- OAuth setup requires a Google Cloud Desktop app client ID and JSON secret file.

## Concepts
- OAuth2 setup
- Google Workspace API
- CLI wrapper
- service scopes
- Google Cloud Console

## Files
- `references/google-workspace.md`
- `scripts/setup.py`
- `scripts/google_api.py`
- `references/gmail-search-syntax.md`

_Importance: 4 · Confidence: 1_
