---
type: CommandRun
title: Stripped BlueBubbles config/env entries across Hermes profiles; one leftover in root config.yaml
description: Ran /tmp/strip_bluebubbles.py and verified with grep across ~/.hermes
resource: agentmemory://observation/obs_mtblavav_79317fc0fe42
tags: ["secret redaction", "config cleanup", ".env management", "Hermes profile configuration", "YAML config verification", "commandrun"]
timestamp: 2026-08-27T14:00:04.853338+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 6
confidence: 1
---
# Summary

The BlueBubbles integration config was stripped from all Hermes .env and profile config.yaml files via a Python script, exiting cleanly. The verification grep, however, still finds "bluebubbles" in the root ~/.hermes/config.yaml even though the script reported removing 0 lines there, indicating a case mismatch or multi-line YAML structure that the removal logic missed. That leftover needs manual inspection to complete the removal.

## Facts
- Script removed bluebubbles lines from .env files: root .env (8), profiles/ai (3), cc (1), develop (3), ollama (1), personal (0), ranch (1), shop (1), systems (3)
- Script removed bluebubbles lines from config.yaml files: profiles/cc (2), develop (2), ollama (2), personal (2), ranch (2), shop (2), systems (2); root config.yaml (0), profiles/ai (0), profiles/default (0)
- Script exited 0; no secret values were printed
- Post-check grep -rln -i "bluebubbles" still matched /Users/davec/.hermes/config.yaml, contradicting its reported "removed 0" line
- Likely cause: case-only or multi-line YAML reference not matched by the script's removal pattern

## Concepts
- secret redaction
- config cleanup
- .env management
- Hermes profile configuration
- YAML config verification

## Files
- `/tmp/strip_bluebubbles.py`
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/.env`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/.env`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/develop/.env`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/.env`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/.env`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/.env`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/.env`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/.env`
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 6 · Confidence: 1_
