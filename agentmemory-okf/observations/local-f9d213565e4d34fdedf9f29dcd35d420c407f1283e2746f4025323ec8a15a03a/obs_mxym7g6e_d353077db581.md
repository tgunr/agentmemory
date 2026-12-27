---
type: discovery
title: Inspected Google Workspace OAuth setup script and hermes venv
description: Explored ~/.hermes/skills/productivity/google-workspace/scripts/setup.py to understand OAuth2 workflow
resource: agentmemory://observation/obs_mxym7g6e_d353077db581
tags: ["Google Workspace OAuth2", "Gmail API scopes", "non-interactive CLI setup script", "hermes-agent venv", "discovery"]
timestamp: 2026-12-22T11:22:56.294950+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The agent ran a diagnostic to locate the hermes executable and inspect the Google Workspace skill's OAuth setup script before interacting with it. The script provides a non-interactive command-line workflow (check, client secret, auth URL, auth code) that the agent mediates for the user. This information should guide any subsequent Gmail/Google Workspace authentication steps.

## Facts
- hermes binary is at /home/davec/.hermes/hermes-agent/.hermes/bin/hermes; the venv bin directory contains packages including fastapi, edge-tts, dotenv, and distro.
- setup.py is a fully non-interactive Google Workspace OAuth2 setup script designed to be driven by the agent via terminal commands.
- Its documented commands are: --check (exit 0 if auth valid), --client-secret /path/to.json, --auth-url (prints OAuth URL), --auth-code CODE (exchanges code for token), --revoke, and --install-deps.
- SCOPES is defined at line 50 and includes Gmail scopes such as gmail.readonly, gmail.send, and gmail.modify; granted_scopes is compared against SCOPES around lines 336-376.
- Token and credential paths are stored under HERMES_HOME: google_token.json, google_client_secret.json, and google_oauth_pending.json, sourced from _hermes_home.get_hermes_home().

## Concepts
- Google Workspace OAuth2
- Gmail API scopes
- non-interactive CLI setup script
- hermes-agent venv

## Files
- `~/.hermes/skills/productivity/google-workspace/scripts/setup.py`

_Importance: 4 · Confidence: 1_
