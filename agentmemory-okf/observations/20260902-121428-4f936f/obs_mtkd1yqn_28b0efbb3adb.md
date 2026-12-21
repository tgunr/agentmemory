---
type: CommandRun
title: Grep "enabled" flags in ~/.hermes/config.yaml
description: Read-only inspection of Hermes config boolean toggles
resource: agentmemory://observation/obs_mtkd1yqn_28b0efbb3adb
tags: ["Hermes configuration", "feature flags", "YAML config inspection", "orchestrator", "tirith", "memory subsystem toggle", "commandrun"]
timestamp: 2026-09-02T17:19:08.059837+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 4
confidence: 1
---
# Summary

Inspected the Hermes agent configuration file to enumerate which subsystems are toggled on or off. Key findings include memory_enabled, user_profile_enabled, orchestrator_enabled, ambient_enabled, ack_enabled, and tirith_enabled all true, while hard_stop_enabled and several other sections are false, plus one non-boolean value "enabled: auto" at line 838. This maps the active feature set of the Hermes runtime.

## Facts
- Command: grep -n "enabled" ~/.hermes/config.yaml | head -30 — exit code 0, no errors
- True flags at lines: 201 enabled: true; 216 warnings_enabled: true; 227 enabled: true; 246 enabled: true; 460 beep_enabled: true; 470 memory_enabled: true; 471 user_profile_enabled: true; 490 orchestrator_enabled: true; 499/503/506/509 enabled: true; 522/525 enabled: true; 583 enabled: true; 591 enabled: true; 613 ambient_enabled: true; 618 ack_enabled: true; 803 tirith_enabled: true
- False/disabled flags at lines: 217 hard_stop_enabled: false; 380 enabled: false; 440 enabled: false; 518 enabled: false; 612 enabled: false; 808 enabled: false; 847 enabled: false; 854 enabled: false; 860 enabled: false
- Line 791 has a bare "enabled:" key (no inline value, nested block); line 838 has "enabled: auto"
- Output truncated by head -30, so later config lines were not shown

## Concepts
- Hermes configuration
- feature flags
- YAML config inspection
- orchestrator
- tirith
- memory subsystem toggle

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
