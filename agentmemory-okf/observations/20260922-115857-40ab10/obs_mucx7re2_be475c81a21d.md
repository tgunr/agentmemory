---
type: FileRead
title: Read Hermes config.yaml personality and infra settings
description: Read /Users/davec/.hermes/config.yaml with offset 200, limit 120
resource: agentmemory://observation/obs_mucx7re2_be475c81a21d
tags: ["Hermes config", "YAML configuration", "AI personalities", "terminal backend ssh", "docker image nikolaik/python-nodejs", "compression settings", "fileread"]
timestamp: 2026-09-22T17:01:03.719335+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 3
confidence: 1
---
# Summary

The agent read lines 200-318 of the Hermes configuration file, capturing personality definitions, terminal/web/browser settings, checkpoint limits, tool loop guardrails, compression parameters, and auxiliary vision configuration. The file is 1260 lines long and the read was truncated, so only a subset was visible. This reveals the behavioral and operational defaults governing the AI coding agent.

## Facts
- File path: /Users/davec/.hermes/config.yaml; total_lines 1260; file_size 30033 bytes; output truncated
- Config defines AI personalities hype, kawaii, and surfer with distinct tone instructions
- Terminal backend is ssh; docker_image is nikolaik/python-nodejs:python3.11-nodejs20; persistent_shell true; lifetime_seconds 300
- Web backend is brave-free; password referenced via ${HERMES_WEB_PASSWORD} environment variable
- Compression enabled with threshold 1.5, target_ratio 0.2, model system, provider apple-fm
- Auxiliary vision provider kilocode, model stepfun/step-3.7-flash:free, timeout 120

## Concepts
- Hermes config
- YAML configuration
- AI personalities
- terminal backend ssh
- docker image nikolaik/python-nodejs
- compression settings

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
