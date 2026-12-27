---
type: discovery
title: Skill: hermes-config-layering — profile configs should overlay global base
description: Architecture skill describing current forked-profile problem and proposed global-base overlay design.
resource: agentmemory://observation/obs_mtf7p78q_9f3d9fc2923e
tags: ["config layering", "profile overlay", "deep merge", "Hermes configuration", "discovery"]
timestamp: 2026-08-30T02:50:23.589396+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 7
confidence: 1
---
# Summary

Loaded the hermes-config-layering skill, which documents that named profiles currently fork the full config rather than inheriting from a global base. It confirms the two-layer merge (DEFAULT_CONFIG ← profile config) and proposes a three-layer stack adding ~/.hermes/config.yaml as a global base, with a per-profile _inherit_global escape hatch and a single loader change in hermes_cli/config.py.

## Facts
- Named profile sets HERMES_HOME = ~/.hermes/profiles/<name>; get_config_path() returns only that profile's own config.yaml.
- load_config() deep-merges exactly two layers: hardcoded DEFAULT_CONFIG (hermes_cli/config.py) then profile config.yaml.
- Root ~/.hermes/config.yaml is NOT read as a base; it is just the implicit default profile, same level as named profiles.
- Each of ~10 profiles (ai, cc, develop, ollama, personal, ranch, shop, systems, default, + root) carries a full ~950–1080-line standalone config.yaml.
- Proposed stack: DEFAULT_CONFIG ← ~/.hermes/config.yaml (global base) ← profiles/<name>/config.yaml (overlay), deep-merged key-by-key, profile wins.
- Implementation: modify load_config() in hermes_cli/config.py to load root config via get_hermes_root() in profile mode, guard against double-loading in root-profile mode.
- Reuse existing _deep_merge helper; add profile-level _inherit_global flag (default true for new profiles, false on import/migration for backward compat).
- Cache safety is a hard requirement: config resolved once at startup and memoized per home.

## Concepts
- config layering
- profile overlay
- deep merge
- Hermes configuration

## Files
- `hermes_cli/config.py`
- `hermes_constants.py`

_Importance: 7 · Confidence: 1_
