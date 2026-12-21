---
type: CommandRun
title: Set Hermes auxiliary.compression config keys to apple-fm local backend
description: Five hermes config set calls against /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mufo4v2s_88d1c16ef82a
tags: ["hermes config set", "auxiliary compression model configuration", "apple-fm provider", "local OpenAI-compatible endpoint", "config key validation warning", "pending service restart", "commandrun"]
timestamp: 2026-09-24T15:10:10.511582+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 6
confidence: 1
---
# Summary

The agent pointed Hermes' auxiliary compression subsystem at a local apple-fm-style OpenAI-compatible endpoint on localhost:8001, setting provider apple-fm, model system, context_length 128000, and timeout 120 in /Users/davec/.hermes/config.yaml. The writes succeeded, but context_length was flagged as an unrecognized key so it may be ignored at runtime. Every command also warned that the running `hermes serve` process (pid 4955) has not been restarted and may still load pre-update code, so the new config likely requires a serve/dashboard relaunch to take effect.

## Facts
- Set auxiliary.compression.provider = apple-fm
- Set auxiliary.compression.model = system
- Set auxiliary.compression.base_url = http://localhost:8001/v1
- Set auxiliary.compression.context_length = 128000
- Set auxiliary.compression.timeout = 120
- All five values written to /Users/davec/.hermes/config.yaml; exit code 0
- auxiliary.compression.context_length is not a recognized config key — saved anyway, Hermes may not read it; --force skips the notice
- Warning repeated for every command: hermes serve [default] pid 4955 has a manual restart pending and may still serve pre-update code
- Remediation: ask the serve [default] owner to relaunch `hermes serve` / `hermes dashboard`, or reconnect Desktop for an SSH backend

## Concepts
- hermes config set
- auxiliary compression model configuration
- apple-fm provider
- local OpenAI-compatible endpoint
- config key validation warning
- pending service restart

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
