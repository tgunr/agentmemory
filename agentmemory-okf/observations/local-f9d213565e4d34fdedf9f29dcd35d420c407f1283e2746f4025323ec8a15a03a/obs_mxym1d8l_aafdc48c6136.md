---
type: Search
title: Searched for existing Google/YouTube credentials and config locations
description: Investigated ~/.hermes and ~/.config for Google account setup
resource: agentmemory://observation/obs_mxym1d8l_aafdc48c6136
tags: ["Google OAuth credentials", "Hermes auth configuration", "YouTube API access", "search"]
timestamp: 2026-12-22T11:18:12.549327+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

Explored the filesystem for existing Google/YouTube authentication setup. Found config references to Google platforms and Chrome/gcloud directories, but no actual Google account credentials or OAuth tokens in the Hermes credentials/secrets/vault directories. The auth.json file exists with provider/credential_pool structure but Google-specific credentials appear absent or stored elsewhere.

## Facts
- ~/.hermes/credentials contains only an empty .google_accounts.json.lock file
- ~/.hermes/secrets contains hermes-backup.pass, README.md, and voipms.env (no Google secrets)
- ~/.hermes/vault contains vault.json.enc, vault.key, and .vault.lock
- ~/.hermes/config.yaml references google_chat, google_meet, google, and youtube-content platforms
- ~/.config contains gcloud, google-chrome, and google-chrome-for-testing directories
- ~/.hermes/auth.json top-level keys: version, providers, credential_pool, updated_at, active_provider, suppressed_sources
- No plaintext Google OAuth credentials found in standard locations

## Concepts
- Google OAuth credentials
- Hermes auth configuration
- YouTube API access

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/auth.json`
- `~/.hermes/credentials/.google_accounts.json.lock`
- `~/.hermes/vault/vault.json.enc`

_Importance: 5 · Confidence: 1_
