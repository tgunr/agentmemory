---
type: Search
title: Hermes CLI environment config key routing discovery
description: Grep investigation of config.py and config_env.py for env variable handling patterns
resource: agentmemory://observation/obs_mxymgtlu_4be8223e1e37
tags: ["environment variable routing", "configuration management", "credential lifecycle", "Hermes CLI config", "search"]
timestamp: 2026-12-22T11:30:13.602631+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

The agent searched the Hermes CLI codebase to understand how environment configuration keys are classified and routed between config.yaml and .env files. The investigation revealed that credential-shaped keys are routed to .env through the provider credential lifecycle, while non-secret settings use a separate config_env_routing module. This clarifies the configuration architecture for environment variables and secret management.

## Facts
- /api/env endpoints (GET, PUT, DELETE) and /api/env/reveal (POST) exist in ~/.hermes/hermes-agent/hermes_cli/web_routers/config_env.py
- set_config_value in config.py routes credential-shaped keys through hermes_cli.credential_lifecycle.save_provider_env_credential when _is_env_config_key(key) is true
- _is_env_config_key returns True for keys in _ENV_CONFIG_KEYS, ending with _API_KEY/_TOKEN/_SECRET, or starting with TERMINAL_SSH
- Non-secret env settings (*_HOME_CHANNEL, *_ALLOWED_USERS) use config_env_routing.is_env_setting_key and write to plain .env path
- _SECRET_CONFIG_KEY_SUFFIXES = (_api_key, _token, _secret, _password, _key, _access_key); _NON_SECRET_KEY_SUFFIXES = (_url, _host, _user, _id, _domain, _scheme)
- No matches found for YOUTUBE/Spotify/SPOTIFY in config.py

## Concepts
- environment variable routing
- configuration management
- credential lifecycle
- Hermes CLI config

## Files
- `~/.hermes/hermes-agent/hermes_cli/web_routers/config_env.py`
- `~/.hermes/hermes-agent/hermes_cli/config.py`
- `~/.hermes/hermes-agent/hermes_cli/config_env_routing.py`

_Importance: 5 · Confidence: 1_
