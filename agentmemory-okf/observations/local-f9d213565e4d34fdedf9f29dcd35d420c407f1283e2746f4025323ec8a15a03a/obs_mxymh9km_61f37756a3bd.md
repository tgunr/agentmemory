---
type: CommandRun
title: Hermes CLI config reconnaissance via execute_code
description: Post-tool-call output from terminal searches of hermes config and env files
resource: agentmemory://observation/obs_mxymh9km_61f37756a3bd
tags: ["Hermes CLI config", "custom providers", "custom endpoints", "env var dashboard", "youtube-content profile config", "commandrun"]
timestamp: 2026-12-22T11:30:34.294827+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

An agent ran terminal commands through execute_code to inspect Hermes CLI configuration. It discovered youtube-content entries in two profile configs, located .env files across three profiles plus a 442-line main env file, and mapped the custom provider/endpoint infrastructure in config_env.py, which handles arbitrary custom env vars and custom endpoint resolution.

## Facts
- Task ID: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
- execute_code ran 4 terminal commands with 5476ms duration, status ok, no error
- youtube-content found in ~/.hermes/profiles/ctc/config.yaml line 1134 and ~/.hermes/profiles/free/config.yaml line 1146
- .env files exist for profiles ctc, free, and systems; ~/.hermes/.env has 442 non-empty lines
- config_env.py implements custom provider/endpoint logic: custom_endpoint_key_env, _custom_endpoint_id, _resolve_custom_endpoint_entry, _models_from_custom_endpoint_entry, category "custom" for arbitrary env vars
- config_env.py line 150 treats provider values "", "custom", or "auto" as delegation targets

## Concepts
- Hermes CLI config
- custom providers
- custom endpoints
- env var dashboard
- youtube-content profile config

## Files
- `~/.hermes/profiles/ctc/config.yaml`
- `~/.hermes/profiles/free/config.yaml`
- `~/.hermes/profiles/ctc/.env`
- `~/.hermes/profiles/free/.env`
- `~/.hermes/profiles/systems/.env`
- `~/.hermes/.env`
- `~/.hermes/hermes-agent/hermes_cli/web_routers/config_env.py`

_Importance: 4 · Confidence: 1_
