---
type: Error
title: Blocked modification of Hermes security-sensitive config
description: patch tool refused to write to profile config file
resource: agentmemory://observation/obs_mtd9mmjs_0c56f7a86405
tags: ["Hermes config", "security-sensitive configuration", "configuration management", "error"]
timestamp: 2026-08-28T18:08:50.341247+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

A patch tool call attempted to modify a Hermes profile config by removing the --no-cd flag from a project invocation command. The write was blocked because the config file is classified as security-sensitive, directing the agent to edit ~/.hermes/config.yaml directly or use the hermes config CLI instead.

## Facts
- Attempted patch to /Users/davec/.hermes/profiles/cc/config.yaml
- Change: removed --no-cd flag from python3 ~/.hermes/skills/productivity/projects/scripts/projects.py use command
- Error: Refusing to write to Hermes config file; agent cannot modify security-sensitive configuration
- Suggested resolution: edit ~/.hermes/config.yaml directly or use 'hermes config' command

## Concepts
- Hermes config
- security-sensitive configuration
- configuration management

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_
