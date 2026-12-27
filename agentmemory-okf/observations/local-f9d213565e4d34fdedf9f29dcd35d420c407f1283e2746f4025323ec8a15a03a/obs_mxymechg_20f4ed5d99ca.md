---
type: CommandRun
title: Inspect Hermes config and CLI module files
description: post_tool_call hook from execute_code running terminal commands via hermes_tools
resource: agentmemory://observation/obs_mxymechg_20f4ed5d99ca
tags: ["Hermes CLI configuration", "exec command skills", "environment schema and catalog modules", "config.yaml inspection", "commandrun"]
timestamp: 2026-12-22T11:28:18.100063+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The agent inspected its own Hermes configuration and CLI module structure to understand available exec commands and environment/catalog files. The config shows skill-based exec commands pointing to scripts in ~/sources/hermes-knowledge, while the CLI directory contains environment loading, schema, and catalog modules. No cookie or youtube-related config was found.

## Facts
- Tool execute_code ran 3 terminal commands with 6011ms duration, status ok, no error
- sed -n '960,1010p' ~/.hermes/config.yaml printed exec command definitions for skills like classify, coding, general, llamacpp-swap, model-switch, optimize, project-detect, route, session-merge, session-move
- grep for 'cookies' in ~/.hermes/config.yaml and ~/.config/yt-dlp returned no output; no cookies files found in either location
- Listing of ~/.hermes/hermes-agent/hermes_cli matched env_/catalog/schema files: catalog_platform_listing.py, catalog_platforms.py, chat_catalog.py, config_env_refs.py, config_env_routing.py, config_schema.py, dotenv_parser.py, env_loader.py, model_catalog.py, models_catalog_static.py, plugin_catalog_presence.py
- task_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a

## Concepts
- Hermes CLI configuration
- exec command skills
- environment schema and catalog modules
- config.yaml inspection

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent/hermes_cli/config_schema.py`
- `~/.hermes/hermes-agent/hermes_cli/env_loader.py`
- `~/.hermes/hermes-agent/hermes_cli/model_catalog.py`
- `~/.config/yt-dlp`

_Importance: 4 · Confidence: 1_
