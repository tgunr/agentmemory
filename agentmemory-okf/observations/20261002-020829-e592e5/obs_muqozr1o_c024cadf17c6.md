---
type: discovery
title: Skill: hermes-config-layering — config layering design
description: Profile configs should overlay a global base, not fork it.
resource: agentmemory://observation/obs_muqozr1o_c024cadf17c6
tags: ["config layering", "deep merge", "profile overlay", "VS Code settings layering", "hermes profiles", "cache safety", "discovery"]
timestamp: 2026-10-02T08:19:39.562046+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 8
confidence: 1
---
# Summary

The skill documents that Hermes currently treats each profile config as a standalone fork with no global base layer, and proposes promoting ~/.hermes/config.yaml into a genuine base that named profiles deep-merge over. Implementation centers on load_config() in hermes_cli/config.py, with an _inherit_global escape hatch and cache-safety constraints.

## Facts
- Skill hermes-config-layering v1.0.0 (author davec) describes profile config overlaying a global base instead of forking it.
- Current architecture: a named profile sets HERMES_HOME = ~/.hermes/profiles/<name>; get_config_path() (hermes_constants.py:1305) returns only get_hermes_home()/config.yaml.
- load_config() deep-merges exactly two layers: hardcoded DEFAULT_CONFIG (hermes_cli/config.py) then the profile's own config.yaml; root ~/.hermes/config.yaml is NOT read as a base.
- Root config is just the implicit "default" profile at the same level as profiles/<name>/config.yaml, not above it.
- Each of ~10 profiles (ai, cc, develop, ollama, personal, ranch, shop, systems, default, + root) carries its own full ~950-1080 line config.yaml; changing root model.default does not propagate.
- Proposed stack: DEFAULT_CONFIG <- ~/.hermes/config.yaml (global user base) <- profiles/<name>/config.yaml (overlay), deep-merged key-by-key with profile winning conflicts.
- Implementation: modify load_config() in hermes_cli/config.py to load root config via get_hermes_root() (HERMES_HOME parent's parent when under profiles/) in profile mode, then deep-merge profile config over it; guard root-profile mode against double-loading.
- Reuse existing _deep_merge helper for recursive merge so nested keys like model.ollama_num_ctx survive overrides.
- Escape hatch: profile-level _inherit_global (default true for new profiles; default false on profile import/migration for backward compatibility).
- Cache safety (HARD): config resolved once at startup and memoized per home before any conversation begins; adding global base must preserve this (details truncated in source).

## Concepts
- config layering
- deep merge
- profile overlay
- VS Code settings layering
- hermes profiles
- cache safety

## Files
- `hermes_cli/config.py`
- `hermes_constants.py`

_Importance: 8 · Confidence: 1_
