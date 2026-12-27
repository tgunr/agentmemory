---
type: CommandRun
title: Hermes secrets SKILL.md content retrieved
description: execute_code read ~/.hermes/skills/.archive/hermes-secrets/SKILL.md and api-key-testing/SKILL.md
resource: agentmemory://observation/obs_mxym9tsr_d2dbc967386b
tags: ["Secret management", ".env file configuration", "Config variable interpolation ${VAR}", "API key storage", "Credential scanning", "gestão de segredos", "commandrun"]
timestamp: 2026-12-22T11:24:47.259677+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 7
confidence: 1
---
# Summary

Retrieved and displayed the Hermes secrets management SKILL.md documentation, which details how Hermes externalizes secrets to .env files, uses ${VAR} interpolation globally in config.yaml, and provides a workflow for scanning, migrating, and purging leaked tokens. Also confirmed where credentials live on this Mac and the dual-storage preference for new API keys.

## Facts
- Hermes stores its own secrets in ~/.hermes/.env and references them from config.yaml as ${VAR}
- .env is loaded into a secret scope at startup via hermes-agent/agent/secret_scope.py load_env_file(home / ".env")
- ${VAR} interpolation is global across config.yaml, not just in mcp_servers.*.env blocks
- cli.py:614 expands ${ENV_VAR} references in config values before bridging to env vars
- skill_utils.py:839-840 applies os.path.expandvars() to any config string containing ${
- secret_scope.py:150-172 resolves ${VAR} from .env secret scope and falls back to os.environ when secret-multiplexing is OFF
- Credential discovery order: Apple Notes (*_API_KEY notes), ~/.hermes/.env and ~/.hermes/profiles/*/.env, shell rc files, Keychain (cookie-encryption keys, not API keys)
- Dual-storage preference: new API keys stored in BOTH ~/.hermes/.env AND Apple Notes note "AI/API Keys"
- Workflow: scan leaked secrets via scan_secrets.py, decide what is a secret, build/extend .env
- Only credentials go to .env; behavioral settings (timeouts, feature flags, display prefs) stay in config.yaml per AGENTS.md
- Files read: ~/.hermes/skills/.archive/hermes-secrets/SKILL.md and ~/.hermes/skills/api-key-testing/SKILL.md

## Concepts
- Secret management
- .env file configuration
- Config variable interpolation ${VAR}
- API key storage
- Credential scanning
- gestão de segredos

## Files
- `~/.hermes/skills/.archive/hermes-secrets/SKILL.md`
- `~/.hermes/skills/api-key-testing/SKILL.md`
- `hermes-agent/agent/secret_scope.py`
- `cli.py`
- `skill_utils.py`

_Importance: 7 · Confidence: 1_
