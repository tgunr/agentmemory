---
type: discovery
title: Hermes gateway platform removal skill documented
description: Viewed hermes-gateway-platforms skill for disabling platforms like BlueBubbles
resource: agentmemory://observation/obs_mtblmhzs_0c6afceb6942
tags: ["hermes gateway platform removal", "BlueBubbles", "config.yaml and .env configuration sources", "launchd restart", "reconnection watcher", "discovery"]
timestamp: 2026-08-27T14:09:07.476152+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-gateway-platforms skill which documents how to fully remove/disable Hermes gateway platforms such as BlueBubbles. The critical insight is that config.yaml enabled: false alone does not stop a platform if its credentials remain in .env; both sources must be cleaned and the gateway restarted via launchd. The skill provides helper scripts, CLI commands, and verification steps.

## Facts
- Skill name: hermes-gateway-platforms; description: Remove/disable Hermes gateway platforms (e.g. BlueBubbles)
- Platform connection state comes from two sources: ~/.hermes/config.yaml platforms block and ~/.hermes/.env variables
- Setting enabled: false in config.yaml is NOT sufficient if the adapter reads credentials from .env; it spawns a reconnection watcher logging Reconnecting <platform> every 60-300s
- Helper script: python3 scripts/strip_platform_env.py <platform> removes ^<PLATFORM>_* lines from .env files
- Main config unset CLI: ~/.hermes/hermes-agent/.venv/bin/python -m hermes_cli.main config unset platforms.<platform>
- Restart gateway with: launchctl kickstart -k gui/$(id -u)/ai.hermes.gateway
- Verification: grep -rln -i <platform> ~/.hermes/.env ~/.hermes/profiles/*/.env ~/.hermes/config.yaml ~/.hermes/profiles/*/config.yaml must return clean

## Concepts
- hermes gateway platform removal
- BlueBubbles
- config.yaml and .env configuration sources
- launchd restart
- reconnection watcher

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`
- `~/.hermes/profiles/*/.env`
- `~/.hermes/profiles/*/config.yaml`
- `scripts/strip_platform_env.py`
- `~/.hermes/hermes-agent/.venv/bin/python`

_Importance: 5 · Confidence: 1_
