---
type: discovery
title: Skill documentation: hermes-gateway-platforms
description: Instructions for fully disabling Hermes gateway platforms
resource: agentmemory://observation/obs_mu9jmfui_6c845f211e13
tags: ["Hermes gateway configuration", "environment variable management", "launchd service management", "platform adapter reconnection loop", "discovery"]
timestamp: 2026-09-20T08:17:15.448469+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 7
confidence: 1
---
# Summary

The user retrieved the documentation for the `hermes-gateway-platforms` skill. This skill details the critical requirement to remove both configuration blocks and environment variables to stop platform reconnection loops in the Hermes gateway.

## Facts
- Disabling a platform in `config.yaml` is insufficient if `.env` credentials exist.
- Presence of `.env` variables triggers a reconnection watcher that logs errors indefinitely.
- Platform variables must be removed from `~/.hermes/.env` and `~/.hermes/profiles/*/.env`.
- The `patch` tool is prohibited from editing `~/.hermes/config.yaml` due to security restrictions.
- The Hermes gateway is managed by launchd and requires a `kickstart` to apply changes.

## Concepts
- Hermes gateway configuration
- environment variable management
- launchd service management
- platform adapter reconnection loop

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`
- `~/.hermes/profiles/*/.env`
- `~/.hermes/profiles/*/config.yaml`
- `scripts/strip_platform_env.py`

_Importance: 7 · Confidence: 1_
