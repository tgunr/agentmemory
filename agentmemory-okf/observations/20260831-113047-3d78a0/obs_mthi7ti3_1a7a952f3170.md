---
type: discovery
title: Hermes secrets skill: externalize to .env and purge leaked tokens
description: Viewed skill hermes-secrets detailing secret migration workflow
resource: agentmemory://observation/obs_mthi7ti3_1a7a952f3170
tags: ["secret externalization", ".env file management", "environment variable interpolation", "Hermes config management", "secret scanning", "discovery"]
timestamp: 2026-08-31T17:20:20.760748+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-secrets skill document, which defines how to externalize Hermes secrets into ~/.hermes/.env and replace literals in config.yaml with ${VAR} references. It includes a discovery order for locating API keys, a masked secret scanner, rules for what belongs in .env versus config.yaml, and the sanctioned hermes config set command because direct config.yaml edits are blocked by an agent guard.

## Facts
- Skill name: hermes-secrets; description: Externalize Hermes secrets to .env; purge leaked tokens.
- Hermes stores secrets in ~/.hermes/.env and references them in config.yaml as ${VAR}; load_env_file(home / ".env") is called by hermes-agent/agent/secret_scope.py at startup.
- ${VAR} interpolation is global across config.yaml, not just mcp_servers.*.env blocks; proof points at cli.py:614, skill_utils.py:839-840, secret_scope.py:150-172.
- secret_scope.py:150-172 resolves ${VAR} from the .env secret scope and falls back to os.environ when secret-multiplexing is OFF.
- Credential discovery order: Apple Notes (*_API_KEY), ~/.hermes/.env and ~/.hermes/profiles/*/.env, shell rc files, Keychain (but "App Safe Storage" entries are Electron cookie-encryption keys, not API keys).
- Scanner: python3 ~/.hermes/skills/hermes-secrets/scripts/scan_secrets.py walks git-tracked non-submodule files, masks literals, exits 1 if any literal secret remains.
- Per AGENTS.md, .env is for secrets only (API keys, tokens, passwords); behavioral settings stay in config.yaml.
- Never overwrite existing .env (often mode 600); read it, then append only missing keys.
- Agent guard refuses direct writes to ~/.hermes/config.yaml; use hermes config set <dotted.key> '${VAR_NAME}' instead, which stores ${…} verbatim via hermes_cli/config.py:_set_nested.

## Concepts
- secret externalization
- .env file management
- environment variable interpolation
- Hermes config management
- secret scanning

## Files
- `~/.hermes/.env`
- `~/.hermes/config.yaml`
- `hermes-agent/agent/secret_scope.py`
- `~/.hermes/skills/hermes-secrets/scripts/scan_secrets.py`
- `references/secret-scan-and-migrate.md`
- `cli.py`
- `skill_utils.py`

_Importance: 5 · Confidence: 1_
