---
type: CommandRun
title: Secret scan of Hermes config.yaml and develop profile dir
description: Checking whether tracked config files contain plaintext credentials
resource: agentmemory://observation/obs_mt4n03rm_eb0c9057b409
tags: ["secret scanning", "environment variable interpolation", "config.yaml credentials audit", "Hermes profiles", "redaction / [REDACTED]", "file permissions 0600", "commandrun"]
timestamp: 2026-08-22T17:13:18.606642+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 5
confidence: 1
---
# Summary

The agent ran a secret-scan across the tracked top-level Hermes config and inspected the develop profile directory to determine whether credentials are committed in plaintext. Top-level config.yaml appears safe: all api_key/password values are either empty, "not-needed" placeholders, or ${ENV_VAR} interpolations (KILOCODE_API_KEY, HERMES_LOCAL_PASSWORD), while actual secrets reside in 0600-permissioned profile files such as .env and auth.json. The per-profile config grep result was truncated, leaving that half of the audit incomplete.

## Facts
- Top-level ~/.hermes/config.yaml (tracked) matched api_key/token/password patterns but all real values are env-var references or placeholders: line 70 api_key: not-needed, line 78 api_key: not-needed, line 96 api_key: ${KILOCODE_API_KEY}, line 109 api_key: not-needed, line 216 password: ${HERMES_LOCAL_PASSWORD}
- Lines 296, 303, 309, 316 have empty api_key: '' values; line 165 is a false positive from prose text ("city of silicon and secrets")
- grep pipeline filtered out token_limit, token_budget, max_tokens, token_usage, comments, and context matches
- Profile dir ~/.hermes/profiles/develop/ exists with mode drwx------ and contains sensitive 0600 files: .env (24498 bytes), auth.json (10687), config.yaml (26052), config.yaml.b[REDACTED] (21946), provider_models_cache.json, state.db (39.6MB)
- Profile dir also contains PERSONA.md, SOUL.md, profile.yaml, projects.db/yaml, skills/ (50 entries), memories/, sessions/, cron/, sandboxes/, lsp/, plugins/
- Grep of profiles/develop/config.yaml for secret patterns was performed but output was truncated, so its findings are not recorded here

## Concepts
- secret scanning
- environment variable interpolation
- config.yaml credentials audit
- Hermes profiles
- redaction / [REDACTED]
- file permissions 0600

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/develop/.env`
- `~/.hermes/profiles/develop/auth.json`
- `~/.hermes/profiles/develop/config.yaml.b[REDACTED]`
- `~/.hermes/profiles/develop/profile.yaml`

_Importance: 5 · Confidence: 1_
