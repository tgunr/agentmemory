---
type: discovery
title: Inspected Hermes develop profile and project registry
description: Terminal command listing ~/.hermes/profiles/develop/ contents and running hermes project list
resource: agentmemory://observation/obs_mxyhccj8_545cee26014d
tags: ["Hermes agent profiles", "projects.db SQLite registry", "hermes project list CLI", "discovery"]
timestamp: 2026-12-22T09:06:46.772740+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

The agent inspected the Hermes develop profile directory to understand the environment and its project tracking. It found a SQLite projects database and one registered project, "freefall", suggesting the workspace tracks a single active project folder. This helps orient subsequent work within the Hermes agent setup.

## Facts
- ~/.hermes/profiles/develop/ contains agentmemory-mirrors.json/.lock, audio_cache, auth.lock, backups, browser-profile, cache, checkpoints, config.yaml (plus config.yaml.bak-am-20261220-083523 and config.yaml.lock), cron, disk-cleanup, environments, gateway.lock, home, hooks, image_cache, log_hash_salt, logs, lsp, memories, pairing, plans, platforms, plugin-data, plugin-update-checks, plugins, processes.json, processes.json.lock
- projects.db exists at /Users/davec/.hermes/profiles/develop/projects.db, size 45056 bytes, modified Dec 20 09:21, owned by user davec
- HERMES_PROFILE environment variable was unset/empty
- hermes project list reports a single project named "freefall" (Freefall) with [1 folder(s)]

## Concepts
- Hermes agent profiles
- projects.db SQLite registry
- hermes project list CLI

## Files
- `/Users/davec/.hermes/profiles/develop/projects.db`
- `~/.hermes/profiles/develop/`

_Importance: 3 · Confidence: 1_
