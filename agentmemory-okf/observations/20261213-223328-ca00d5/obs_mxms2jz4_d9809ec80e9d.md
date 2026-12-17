---
type: CommandRun
title: Inspect Hermes CLI Configuration and Model Help
description: Running help commands for hermes config and hermes model
resource: agentmemory://observation/obs_mxms2jz4_d9809ec80e9d
tags: ["CLI interface", "module version mismatch", "gateway restart", "model provider cache", "commandrun"]
timestamp: 2026-12-14T04:33:51.520666+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 4
confidence: 1
---
# Summary

The user executed help commands to understand the Hermes CLI interface. The output revealed a critical warning about outdated running gateways following a code update, suggesting a need for `hermes gateway restart`.

## Facts
- A warning indicates a previous `hermes update` requires a gateway restart to prevent mixed `sys.modules`.
- `hermes config` supports subcommands: show, edit, get, set, unset, path, env-path, check, migrate.
- `hermes model` supports a `--refresh` flag to wipe disk cache and re-fetch provider model lists.
- `hermes model` includes options for portal-url, inference-url, client-id, and OAuth scopes.

## Concepts
- CLI interface
- module version mismatch
- gateway restart
- model provider cache

_Importance: 4 · Confidence: 1_
