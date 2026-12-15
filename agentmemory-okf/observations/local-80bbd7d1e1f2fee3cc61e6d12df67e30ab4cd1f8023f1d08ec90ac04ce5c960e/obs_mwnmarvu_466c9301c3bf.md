---
type: FileRead
title: Read Google Workspace Skill Documentation
description: Reviewing setup and execution logic for productivity-tools skill
resource: agentmemory://observation/obs_mwnmarvu_466c9301c3bf
tags: ["OAuth2 setup", "Google Workspace API", "CLI wrapper", "Google Cloud Console", "service scoping", "fileread"]
timestamp: 2026-11-19T14:00:21.158785+00:00
source: agentmemory
session_id: local-80bbd7d1e1f2fee3cc61e6d12df67e30ab4cd1f8023f1d08ec90ac04ce5c960e
importance: 5
confidence: 1
---
# Summary

I read the documentation for the Google Workspace skill to understand its integration, setup requirements, and decision logic. This informs how to guide users through OAuth configuration and when to suggest alternative skills like `himalaya`.

## Facts
- The skill uses a thin CLI wrapper `scripts/google_api.py` and prefers the `gws` backend if installed.
- Setup involves an OAuth2 flow using `scripts/setup.py`.
- Users needing "Email only" should use the `himalaya` skill instead of this one to avoid Google Cloud project complexity.
- Setup requires creating a "Desktop app" OAuth client ID in Google Cloud Console.
- The setup process is non-interactive and must triage user needs (services required and Advanced Protection status) before proceeding.

## Concepts
- OAuth2 setup
- Google Workspace API
- CLI wrapper
- Google Cloud Console
- service scoping

## Files
- `references/google-workspace.md`
- `scripts/setup.py`
- `scripts/google_api.py`
- `references/gmail-search-syntax.md`

_Importance: 5 · Confidence: 1_
