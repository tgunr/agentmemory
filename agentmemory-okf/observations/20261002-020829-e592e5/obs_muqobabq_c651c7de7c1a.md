---
type: CommandRun
title: Hermes profile config and cron directory inspection
description: Verified live config paths and confirmed retiring profiles have no jobs.json
resource: agentmemory://observation/obs_muqobabq_c651c7de7c1a
tags: ["Hermes CLI profiles", "config path resolution", "cron state", "commandrun"]
timestamp: 2026-10-02T08:00:38.148479+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

Inspected Hermes profile configuration resolution and cron state for retiring profiles. Active named profiles resolve to their own config files, while `default` resolves to the top-level Hermes config. The retiring profiles retain cron runtime state but have no `jobs.json` job definitions.

## Facts
- `hermes -p worker`, `cc`, `ollama`, and `ai` resolved to their respective `profiles/*/config.yaml` paths.
- `hermes -p default` resolved to `/Users/davec/.hermes/config.yaml`, not `profiles/default/config.yaml`.
- Retiring profiles `personal`, `shop`, and `ranch` each have cron directories with lock files, `executions.db`, output directories, and ticker heartbeat/success files.
- No `jobs.json` exists in `profiles/personal/cron`, `profiles/shop/cron`, or `profiles/ranch/cron`.
- The command exited with code 1 because the final `ls` checks for missing `jobs.json` files.

## Concepts
- Hermes CLI profiles
- config path resolution
- cron state

## Files
- `/Users/davec/.hermes/profiles/worker/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/personal/cron`
- `/Users/davec/.hermes/profiles/shop/cron`
- `/Users/davec/.hermes/profiles/ranch/cron`

_Importance: 4 · Confidence: 1_
