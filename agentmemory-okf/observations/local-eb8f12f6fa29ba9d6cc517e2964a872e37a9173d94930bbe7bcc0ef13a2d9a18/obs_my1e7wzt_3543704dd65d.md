---
type: CommandRun
title: Listed ~/.hermes contents and searched Amazon references
description: Searched common Hermes config/env files for "amazon"; no matches shown
resource: agentmemory://observation/obs_my1e7wzt_3543704dd65d
tags: ["Hermes configuration", "Amazon access", "commandrun"]
timestamp: 2026-12-24T10:02:39.689640+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 2
confidence: 1
---
# Summary

A shell command searched common Hermes configuration and environment files for "amazon" and then listed the contents of ~/.hermes. No Amazon-related config files were found in the searched locations, while the directory listing revealed the Hermes home structure and several config/auth entries.

## Facts
- Ran grep -rli 'amazon' across ~/.hermes/*.yaml, *.env, .env, and ~/.config/hermes; no matching files were printed.
- Listed the first 40 entries in /home/davec/.hermes.
- Observed entries including config.yaml, auth.json, auth.lock, amazon-access, assets, backups, and multiple config backups.
- Command completed successfully with exit code 0.

## Concepts
- Hermes configuration
- Amazon access

## Files
- `/home/davec/.hermes`

_Importance: 2 · Confidence: 1_
