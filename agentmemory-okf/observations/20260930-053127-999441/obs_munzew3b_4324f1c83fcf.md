---
type: Observation
title: Hermes Config Layering skill retrieved
description: Viewing hermes-config-layering skill documentation
resource: agentmemory://observation/obs_munzew3b_4324f1c83fcf
tags: ["configuration layering", "deep merge", "Hermes config", "config.yaml overlay", "observation"]
timestamp: 2026-09-30T10:48:03.574076+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 6
confidence: 1
---
# Summary

Retrieved the hermes-config-layering skill which documents the current Hermes config resolution architecture and a proposed design for layering a global base config under profile overlays. The skill confirms via source inspection that profiles are currently standalone forks rather than overlays, and outlines implementation requirements including a single loader change, recursive deep merge, an inheritance escape hatch, and cache safety.

## Facts
- Skill name: hermes-config-layering, version 1.0.0, author davec
- Description: Profile configs should overlay a global base, not fork it.
- Current architecture: load_config() deep-merges DEFAULT_CONFIG with only the profile config.yaml; root ~/.hermes/config.yaml is not read as a base layer
- Each of 10 profiles carries a full standalone ~950-1080-line config.yaml; root model.default changes do not propagate to named profiles
- Proposed design: DEFAULT_CONFIG <- ~/.hermes/config.yaml (global base) <- profiles/<name>/config.yaml (overlay), deep-merged key-by-key
- Implementation requires modifying load_config() in hermes_cli/config.py, reusing _deep_merge, adding _inherit_global: false escape hatch, and ensuring cache safety
- Tags: hermes, config, profiles, configuration, architecture

## Concepts
- configuration layering
- deep merge
- Hermes config
- config.yaml overlay

## Files
- `hermes_cli/config.py`
- `hermes_constants.py`
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
