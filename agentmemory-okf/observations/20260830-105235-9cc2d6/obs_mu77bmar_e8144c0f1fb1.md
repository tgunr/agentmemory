---
type: discovery
title: Hermes config layering skill: global base + profile overlay
description: Skill documents proposed architecture for profile config inheritance
resource: agentmemory://observation/obs_mu77bmar_e8144c0f1fb1
tags: ["config layering", "profile inheritance", "deep merge", "global base config", "VS Code settings layering", "discovery"]
timestamp: 2026-09-18T16:57:22.849748+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 7
confidence: 1
---
# Summary

The skill describes current Hermes config resolution as two layers (hardcoded defaults plus a standalone per-profile config.yaml) with no inheritance from the root config. It proposes promoting ~/.hermes/config.yaml to a genuine global base layer that named profiles deep-merge on top of, with a recursive merge, an _inherit_global escape hatch, and strict cache safety.

## Facts
- Named profile sets HERMES_HOME = ~/.hermes/profiles/<name>; get_config_path() returns only that profile's config.yaml
- load_config() deep-merges DEFAULT_CONFIG with the profile's config.yaml; root ~/.hermes/config.yaml is never read as a base
- Each of 10 profiles (ai, cc, develop, ollama, personal, ranch, shop, systems, default, + root) carries a full standalone ~950-1080 line config.yaml
- Proposed stack: code DEFAULT_CONFIG <- ~/.hermes/config.yaml (global base) <- profiles/<name>/config.yaml (overlay), deep-merged key-by-key, profile wins on conflict
- Implementation: modify load_config() in hermes_cli/config.py; in profile mode first load root config via get_hermes_root() then merge profile over it; guard against double-load in root-profile mode
- Reuse existing _deep_merge helper for recursive merge
- Escape hatch: profile-level _inherit_global flag (default true for new profiles, false on import/migration for backward compat)
- Config is resolved once at startup and memoized per home; cache safety is a hard requirement

## Concepts
- config layering
- profile inheritance
- deep merge
- global base config
- VS Code settings layering

## Files
- `hermes_cli/config.py`
- `hermes_constants.py`

_Importance: 7 · Confidence: 1_
