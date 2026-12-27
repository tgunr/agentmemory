---
type: CommandRun
title: Hermes config/session diagnostic blocked by missing PyYAML
description: Terminal inspection of ~/.hermes/config.yaml and recent session counts across profiles
resource: agentmemory://observation/obs_muqmisyc_9062dfe43ff5
tags: ["PyYAML missing", "YAML config inspection", "profile session counts", "Kanban/dispatch configuration", "commandrun"]
timestamp: 2026-10-02T07:10:29.650042+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 2
confidence: 1
---
# Summary

A terminal diagnostic tried to inspect the Hermes root Kanban/dispatch configuration and count recent sessions across profiles. The configuration inspection aborted before printing any keys because PyYAML was unavailable, while the session scan completed and showed activity only in the ollama profile.

## Facts
- Command ran in ~/.hermes and attempted to load config.yaml with Python yaml.safe_load.
- The Python step failed with ModuleNotFoundError: No module named 'yaml', so Kanban/dispatch settings and top-level keys were not printed.
- Last-7-day session file counts per profile were: ollama=8; ai=0, cc=0, default=0, designer=0, personal=0, ranch=0, shop=0, systems=0.
- The shell command exited with code 0 even though config parsing failed.

## Concepts
- PyYAML missing
- YAML config inspection
- profile session counts
- Kanban/dispatch configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
