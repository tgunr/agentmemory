---
type: CommandRun
title: Hermes project list across profiles
description: Compared default and develop profile project registries
resource: agentmemory://observation/obs_mxyhiroe_a508f513ac0a
tags: ["Hermes CLI", "profile isolation", "project registry", "commandrun"]
timestamp: 2026-12-22T09:11:46.334273+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

The command compared Hermes project listings for the default and develop profiles. It shows that project registries are profile-specific, with develop containing only freefall while default matches the unprofiled listing.

## Facts
- HERMES_HOME was unset during the command.
- Default/no-profile project list returned website, openwarp, dxf, develop, and hermes.
- `hermes -p develop project list` returned only freefall.
- `hermes -p default project list` returned the same five projects as no profile.
- Command completed successfully with exit code 0.

## Concepts
- Hermes CLI
- profile isolation
- project registry

_Importance: 4 · Confidence: 1_
