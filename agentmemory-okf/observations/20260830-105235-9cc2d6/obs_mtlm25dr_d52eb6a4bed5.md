---
type: CommandRun
title: Hermes services and processes discovered on macOS
description: Terminal query for launchctl services and python processes matching hermes
resource: agentmemory://observation/obs_mtlm25dr_d52eb6a4bed5
tags: ["launchctl services", "hermes_cli serve", "Electron helper processes", "commandrun"]
timestamp: 2026-09-03T14:18:59.372713+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to inspect Hermes-related system services and processes on macOS. The output reveals multiple launchctl daemons (webui, gateway, git autocommit, obsidian backfill) and an active hermes_cli serve process bound to localhost, indicating the Hermes desktop agent is currently running.

## Facts
- launchctl services found: ai.hermes.webui-watchdog, ai.hermes.webui, com.davec.hermes.gitautocommit, ai.hermes.gateway, ai.hermes.basic-memory-obsidian-backfill, application.com.nousresearch.hermes...
- Running python process: /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main --profile default serve --host 127.0.0.1 --port 0 (PID 33645)
- Hermes app installed at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/
- Electron helper processes running: Hermes Helper (GPU process) and Hermes Helper (Renderer)

## Concepts
- launchctl services
- hermes_cli serve
- Electron helper processes

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`

_Importance: 5 · Confidence: 1_
