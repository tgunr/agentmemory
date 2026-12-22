---
type: CommandRun
title: Explored hermes-agent project directory structure
description: Listed contents of ~/.hermes/hermes-agent and its desktop app subdirectory
resource: agentmemory://observation/obs_mxyhak6e_1f52c718a25e
tags: ["Hermes agent project structure", "desktop app directory layout", "commandrun"]
timestamp: 2026-12-22T09:05:23.366190+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

A terminal command listed the contents of the hermes-agent project root and its desktop application subdirectory. The output reveals a Python-based agent project with a desktop app containing documentation, assets, build artifacts, and e2e tests, plus root-level configuration for Docker, Nix, CLI, and various agent modules.

## Facts
- Command: ls ~/.hermes/hermes-agent/apps/desktop 2>/dev/null | head; ls ~/.hermes/hermes-agent | head -30
- Desktop app contents: AGENTS.md, assets, build, BUILDING.md, components.json, DESIGN.md, dist, dist-webapp, docs, e2e, __pycache__
- Root contents include: cli.py, Dockerfile, docker-compose.yml, flake.nix, CONTRIBUTING.md, CONTRIBUTING.es.md, AGENTS.md, apps/, assets/, gateway/, hermes/, hermes_agent/, acp_adapter, batch_runner.py, bots/, browser/, cron/, docker/, evals/
- Exit code 0, no error, duration 107ms

## Concepts
- Hermes agent project structure
- desktop app directory layout

## Files
- `~/.hermes/hermes-agent/apps/desktop`
- `~/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_
