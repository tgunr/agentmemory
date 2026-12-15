---
type: file_edit
title: Update Hermes config to use tq_switch.sh
description: Refactoring TurboQuant control commands in config.yaml
resource: agentmemory://observation/obs_mt9vsvxb_ebd6f908463e
tags: ["CLI configuration", "Bash scripting", "TurboQuant", "file_edit"]
timestamp: 2026-08-26T09:18:29.276532+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The configuration for TurboQuant management was updated to use a unified switch script (tq_switch.sh) instead of specific model scripts. This centralizes the switching logic for the 8B model in the Hermes profile.

## Facts
- Replaced direct execution of tq08.sh with tq_switch.sh 8
- Updated tq08-stop to use tq_switch.sh stop
- Modified /Users/davec/.hermes/profiles/default/config.yaml

## Concepts
- CLI configuration
- Bash scripting
- TurboQuant

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
