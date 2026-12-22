---
type: CommandRun
title: Inspected ~/jo directory and Hermes profiles
description: Terminal listing of home config directory and available Hermes profiles
resource: agentmemory://observation/obs_mxk24w1j_efd1d21954b9
tags: ["Hermes profiles", "environment configuration", "backup files", "commandrun"]
timestamp: 2026-12-12T06:52:18.103835+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 3
confidence: 1
---
# Summary

The agent inspected the ~/jo project directory, its config.yaml, and the Hermes profile layout. This established the environment structure and shows config and env backups are present for the project.

## Facts
- ~/jo directory owned by davec with ~244MB total contents, containing .env (329 bytes, mode 600) and .env.bak-20261019T082712Z, .env.bak-20261023T142946Z, .env.bak-20261030T054057Z backups
- ~/jo/config.yaml exists, 6678 bytes, modified 2026-12-12 00:52
- ~/.hermes/profiles contains directories: ai, cc, default, designer, ollama, systems, worker
- Command completed with exit code 0; no errors

## Concepts
- Hermes profiles
- environment configuration
- backup files

## Files
- `/Users/davec/jo/config.yaml`
- `/Users/davec/jo/.env`
- `/Users/davec/.hermes/profiles`

_Importance: 3 · Confidence: 1_
