---
type: discovery
title: Viewed google-workspace skill details
description: Gmail, Calendar, Drive, Docs, Sheets via gws CLI or Python
resource: agentmemory://observation/obs_my079iav_80beca722698
tags: ["Google Workspace", "OAuth2", "gws CLI", "Hermes skills", "Gmail", "Calendar", "Drive", "Sheets", "discovery"]
timestamp: 2026-12-23T14:00:10.471962+00:00
source: agentmemory
session_id: local-110f57d629d55910ea800db87fedd0b011fb96e375ca4f28f0b65878edb19ff6
importance: 3
confidence: 1
---
# Summary

Inspected the google-workspace skill definition to understand its capabilities and setup flow. It covers Gmail, Calendar, Drive, Contacts, Sheets, and Docs via OAuth2, preferring the gws CLI backend with a Python fallback, and documents non-interactive setup steps plus a himalaya alternative for email-only needs.

## Facts
- Skill google-workspace v1.2.0 by Nous Research, MIT license, platforms linux/macos/windows
- Provides Gmail, Calendar, Drive, Contacts, Sheets, Docs through Hermes-managed OAuth and a thin CLI wrapper
- Prefers gws CLI as execution backend when installed, otherwise falls back to bundled Python client (scripts/google_api.py)
- Required credential files: google_token.json and google_client_secret.json
- Setup via scripts/setup.py with --check, --install-deps, --services flags; non-interactive step-by-step flow
- References: references/gmail-search-syntax.md and references/daily-brief.md
- Related skill himalaya recommended for email-only use cases (Gmail App Password, no Google Cloud project)

## Concepts
- Google Workspace
- OAuth2
- gws CLI
- Hermes skills
- Gmail
- Calendar
- Drive
- Sheets
- Docs
- himalaya

_Importance: 3 · Confidence: 1_
