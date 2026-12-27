---
type: CommandRun
title: Python yaml import failed while reading Hermes config files
description: Terminal command attempted to load develop and default config.yaml but PyYAML is not installed
resource: agentmemory://observation/obs_mupx1rwd_9a096e92f4e6
tags: ["Python yaml import", "ModuleNotFoundError", "Hermes config.yaml", "commandrun"]
timestamp: 2026-10-01T19:17:24.730009+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

A terminal command tried to inspect Hermes configuration YAML files using Python's yaml module, but PyYAML is not installed in the active interpreter, causing both config reads to fail with ModuleNotFoundError. No configuration values were retrieved.

## Facts
- Command ran python3 -c with yaml.safe_load on /Users/davec/.hermes/profiles/develop/config.yaml and /Users/davec/.hermes/config.yaml
- Both attempts failed with ModuleNotFoundError: No module named 'yaml'
- Exit code was 1; hint suggests activating project venv or installing PyYAML if genuinely absent
- Intended to print 'terminal' and 'model' keys from develop config, and 'terminal' key from default config

## Concepts
- Python yaml import
- ModuleNotFoundError
- Hermes config.yaml

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
