---
type: discovery
title: Hermes Config Layering Skill Definition
description: Profile configs should overlay a global base, not fork it
resource: agentmemory://observation/obs_mtf7i61x_6f60d1f54a0b
tags: ["config layering", "deep merge", "profile inheritance", "hermes config", "_inherit_global", "discovery"]
timestamp: 2026-08-30T02:44:55.456025+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 7
confidence: 1
---
# Summary

The skill_view retrieved the hermes-config-layering skill documenting that Hermes profiles are currently standalone forks rather than overlays of a global base config. The proposal promotes root ~/.hermes/config.yaml into a genuine base layer that named profiles deep-merge on top of, matching VS Code default < user < workspace layering, with an _inherit_global escape hatch for backward compatibility.

## Facts
- Skill name: hermes-config-layering, version 1.0.0, author davec, license MIT, tags: hermes, config, profiles, configuration, architecture
- Current architecture: load_config() deep-merges only DEFAULT_CONFIG with profile config.yaml (2 layers); root ~/.hermes/config.yaml is NOT read as a base layer
- get_config_path() in hermes_constants.py:1305 returns only the profile's own config.yaml at HERMES_HOME = ~/.hermes/profiles/<name>
- Each of 10 profiles carries a standalone full config.yaml (~950-1080 lines); changes to root model.default do not propagate to named profiles
- Proposed design: three-layer deep merge DEFAULT_CONFIG ← ~/.hermes/config.yaml (global base) ← profiles/<name>/config.yaml (overlay); profile wins on key conflict
- Implementation requirements: modify load_config() in hermes_cli/config.py; add _inherit_global: false escape hatch; cache safety required for startup memoization

## Concepts
- config layering
- deep merge
- profile inheritance
- hermes config
- _inherit_global

## Files
- `hermes_cli/config.py`
- `hermes_constants.py`

_Importance: 7 · Confidence: 1_
