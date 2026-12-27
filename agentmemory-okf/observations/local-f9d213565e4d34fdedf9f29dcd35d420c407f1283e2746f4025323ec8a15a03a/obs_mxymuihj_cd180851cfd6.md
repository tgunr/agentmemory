---
type: CommandRun
title: Hermes CLI env var config grep search
description: Searched Hermes CLI config files for OPTIONAL_ENV_VARS and Google/YouTube API key references
resource: agentmemory://observation/obs_mxymuihj_cd180851cfd6
tags: ["environment variable configuration", "API key management", "Hermes CLI config defaults", "commandrun"]
timestamp: 2026-12-22T11:40:52.375267+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

Searched Hermes CLI configuration files to understand how optional environment variables and Google/YouTube API keys are configured. Found GOOGLE_API_KEY and GEMINI_API_KEY definitions in config_defaults.py, with an override mechanism noted in config_defaults_voice.py. No YouTube-specific env vars were found in the searched files.

## Facts
- Executed 4 grep commands via hermes_tools terminal with 8617ms duration, status ok, no errors
- OPTIONAL_ENV_VARS referenced in config.py lines 192, 563, 615, 1261, 1263
- GOOGLE_API_KEY defined at config_defaults.py line 2675 with description 'Google AI Studio API key (also recognized as GEMINI_API_KEY)'
- GEMINI_API_KEY defined at config_defaults.py line 2677 as alias for GOOGLE_API_KEY
- config_defaults_voice.py line 77 mentions optional api_key key overrides GEMINI_API_KEY / GOOGLE_API_KEY
- No YOUTUBE matches found in config_defaults_env.py
- Env-related config files present: config_defaults_env.py, config_env_refs.py, config_env_routing.py, config_provider_env.py, dotenv_parser.py, env_loader.py, gateway_bundled_env.py, gateway_restart_env.py, kanban_worker_env.py, plugins_session_env.py

## Concepts
- environment variable configuration
- API key management
- Hermes CLI config defaults

## Files
- `~/.hermes/hermes-agent/hermes_cli/config.py`
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `~/.hermes/hermes-agent/hermes_cli/config_defaults_env.py`
- `~/.hermes/hermes-agent/hermes_cli/config_defaults_voice.py`

_Importance: 4 · Confidence: 1_
