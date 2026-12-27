---
type: Error
title: Failed to create Hermes gateway platforms skill
description: skill_manage create rejected: description too long
resource: agentmemory://observation/obs_mtblkh0l_9ff6a233ef54
tags: ["Hermes gateway platform configuration", ".env environment variables", "config.yaml enabled flag", "launchd gateway restart", "skill description length constraint", "error"]
timestamp: 2026-08-27T14:07:32.899516+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

A request to create a configuration skill for Hermes gateway platforms was rejected because the description field was 206 characters, exceeding the 60-character limit. The skill body documents that platform connections are sourced from both config.yaml and .env, and that setting enabled:false is insufficient if .env credentials remain. The description must be shortened to a single sentence under 60 chars with all detail moved into the skill body.

## Facts
- Tool: skill_manage, action: create, category: configuration
- Error: description was 206 chars, exceeds 60-char system-prompt budget
- Skill covers Hermes gateway platforms: BlueBubbles, Telegram, Email
- Critical gotcha: config.yaml enabled:false does not stop platform if .env credentials exist
- Removal requires stripping .env vars, removing config block, restarting via launchctl kickstart

## Concepts
- Hermes gateway platform configuration
- .env environment variables
- config.yaml enabled flag
- launchd gateway restart
- skill description length constraint

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`
- `~/.hermes/profiles/*/.env`
- `~/.hermes/profiles/*/config.yaml`

_Importance: 4 · Confidence: 1_
