---
type: CommandRun
title: Inspect profile roster and kanban eligibility configuration
description: Attempting to list agent profiles and locate roster/kanban logic in hermes_cli
resource: agentmemory://observation/obs_mupvr4p1_c87515876c4d
tags: ["agent profiles", "roster polling", "kanban eligibility", "configuration management", "commandrun"]
timestamp: 2026-10-01T18:41:08.484450+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

The user attempted to audit the agent profile descriptions and the logic governing kanban eligibility. The python-based profile listing failed due to environment issues, but grep successfully identified relevant code comments in hermes_cli/profiles.py regarding roster polling and configuration.

## Facts
- The python snippet failed to execute due to a missing 'ruamel' module.
- hermes_cli/profiles.py contains logic for 'Bots roster' at line 611.
- The roster is described as presentation-only, similar to 'display_name'.
- The roster polls every 5s per connection and likely uses an installer-seeded config.yaml.

## Concepts
- agent profiles
- roster polling
- kanban eligibility
- configuration management

## Files
- `hermes_cli/profiles.py`

_Importance: 4 · Confidence: 1_
