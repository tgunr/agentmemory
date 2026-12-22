---
type: CommandRun
title: Inspected hermes launchd services and gateway process
description: Terminal command listing hermes agents, gateway PID 25990, and profile .env symlinks
resource: agentmemory://observation/obs_mx8z11ot_c3cc3a562680
tags: ["launchd", "hermes gateway process", "macOS process inspection", "commandrun"]
timestamp: 2026-12-04T12:39:52.013104+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was run to inspect the hermes service ecosystem on macOS. It listed multiple launchd agents related to hermes (webui, gateway, gitautocommit, watchdog, memory backfill), confirmed the gateway process PID 25990 is a python3 process tied to /Users/davec/.hermes/hermes-agent, and began enumerating .env symlinks across named profiles. This matters because it establishes the running hermes infrastructure and agent location for further investigation or remediation.

## Facts
- Command completed in 194ms with status ok, no error
- Task ID: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
- launchd hermes agents: ai.hermes.webui-watchdog, application.com.nousresearch.hermes..., ai.hermes.webui, com.davec.hermes.gitautocommit, ai.hermes.gateway, ai.hermes.basic-memory-obsidian-backfill
- Gateway process PID 25990 (PPID 21624) running python3 from /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3 with sys.path including /Users/davec/.hermes/hermes-agent
- Command attempted to readlink .env symlinks for profiles ai, cc, designer, ollama, systems under ~/.hermes/profiles
- Output includes a hermes closure repair function referencing hermes-agent git repository and hermes-update-recovery manifest verification

## Concepts
- launchd
- hermes gateway process
- macOS process inspection

## Files
- `/Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3`
- `/Users/davec/.hermes/hermes-agent`
- `~/.hermes/profiles/ai/.env`
- `~/.hermes/profiles/cc/.env`
- `~/.hermes/profiles/designer/.env`
- `~/.hermes/profiles/ollama/.env`
- `~/.hermes/profiles/systems/.env`

_Importance: 5 · Confidence: 1_
