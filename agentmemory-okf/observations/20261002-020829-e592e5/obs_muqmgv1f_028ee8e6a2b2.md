---
type: discovery
title: Hermes config layering skill: profile configs should overlay global base
description: Verified architecture and proposed 3-layer deep-merge design
resource: agentmemory://observation/obs_muqmgv1f_028ee8e6a2b2
tags: ["config layering", "profile overlay", "deep merge", "Hermes config", "discovery"]
timestamp: 2026-10-02T07:08:59.040774+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 7
confidence: 1
---
# Summary

The skill documents the verified current two-layer config architecture and proposes promoting the root ~/.hermes/config.yaml into a genuine global base layer that named profiles deep-merge on top of, like VS Code global/user/workspace layering. It specifies implementation requirements including a single loader change, recursive deep merge, an _inherit_global escape hatch, and cache safety.

## Facts
- Named profile sets HERMES_HOME = ~/.hermes/profiles/<name>
- get_config_path() returns only the profile's own config.yaml; root ~/.hermes/config.yaml is NOT read as a base
- load_config() deep-merges DEFAULT_CONFIG (hardcoded) ← profile config.yaml (two layers, standalone)
- Each of 10 profiles (ai, cc, develop, ollama, personal, ranch, shop, systems, default, + root) carries its own full ~950-1080 line config.yaml
- Proposed stack: DEFAULT_CONFIG ← ~/.hermes/config.yaml (global base) ← profiles/<name>/config.yaml (overlay), deep-merged key-by-key
- Implementation: modify load_config() in hermes_cli/config.py; use get_hermes_root() for root path; guard root-profile mode against double-load
- Escape hatch: profile-level _inherit_global (default true for new profiles, false on import/migration for backward compat)
- Config is memoized per home at startup; cache safety is a hard constraint

## Concepts
- config layering
- profile overlay
- deep merge
- Hermes config

## Files
- `hermes_cli/config.py`
- `hermes_constants.py`

_Importance: 7 · Confidence: 1_
