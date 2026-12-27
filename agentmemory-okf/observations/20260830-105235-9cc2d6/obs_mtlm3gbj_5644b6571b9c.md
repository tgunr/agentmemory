---
type: CommandRun
title: Checked Hermes profiles config.yaml existence and backend PID
description: Verified profile configuration files and running hermes serve processes
resource: agentmemory://observation/obs_mtlm3gbj_5644b6571b9c
tags: ["Hermes profiles", "config.yaml configuration files", "backend process management", "hermes serve", "commandrun"]
timestamp: 2026-09-03T14:20:00.220024+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to list all Hermes profiles and check whether each has a config.yaml file, then checked for any running backend process serving the default profile. All nine profiles have config.yaml present, but no hermes serve process is active for the default profile, indicating the backend may not be running.

## Facts
- 9 profiles exist under ~/.hermes/profiles/: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- All 9 profiles have a config.yaml file present
- No backend process matching 'hermes serve --profile default' is currently running
- Command exit code was 0 with no errors

## Concepts
- Hermes profiles
- config.yaml configuration files
- backend process management
- hermes serve

## Files
- `~/.hermes/profiles/*/config.yaml`

_Importance: 4 · Confidence: 1_
