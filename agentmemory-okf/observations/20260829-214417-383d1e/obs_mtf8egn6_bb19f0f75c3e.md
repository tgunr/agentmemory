---
type: discovery
title: Skill "hermes-config-layering": profile configs should overlay global base, not fork it
description: Architecture skill describing current config layering and proposed three-layer merge
resource: agentmemory://observation/obs_mtf8egn6_bb19f0f75c3e
tags: ["config layering", "profile overlay", "deep merge", "Hermes profiles", "configuration inheritance", "discovery"]
timestamp: 2026-08-30T03:10:02.174185+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 7
confidence: 1
---
# Summary

The hermes-config-layering skill documents that Hermes currently treats each named profile as a standalone full config forked from the root, with no inheritance. It proposes promoting root ~/.hermes/config.yaml into a genuine base layer that profiles deep-merge on top of, with recursive merge, an _inherit_global escape hatch, and startup memoization safety.

## Facts
- Skill authored by davec, version 1.0.0, MIT license, platforms linux/macos/windows
- Current architecture: named profile sets HERMES_HOME = ~/.hermes/profiles/<name>
- get_config_path() (hermes_constants.py:1305) returns only get_hermes_home()/config.yaml, no global base read
- load_config() deep-merges DEFAULT_CONFIG (hardcoded in hermes_cli/config.py) with the profile's config.yaml only
- Root ~/.hermes/config.yaml is treated as implicit "default" profile, not as a base layer above profiles
- Each of 10 profiles (ai, cc, develop, ollama, personal, ranch, shop, systems, default, + root) carries a full ~950-1080 line config.yaml forked from root
- Changing root model.default does not propagate to named profiles; profiles/ollama/config.yaml has its own model and providers blocks
- Proposed stack: DEFAULT_CONFIG ← ~/.hermes/config.yaml (global user base) ← profiles/<name>/config.yaml (overlay), deep-merged key-by-key, profile wins
- Implementation: modify load_config() in hermes_cli/config.py to load root config via get_hermes_root() in profile mode then deep-merge profile over it; guard root-profile mode against double-load
- Reuse existing _deep_merge helper for recursive merge so model.default overrides but model.ollama_num_ctx survives
- Escape hatch: profile-level _inherit_global (default true for new profiles; default false on import/migration for backward compat)
- Cache safety: config resolved once at startup and memoized per home; adding global base must preserve this

## Concepts
- config layering
- profile overlay
- deep merge
- Hermes profiles
- configuration inheritance

## Files
- `hermes_cli/config.py`
- `hermes_constants.py`

_Importance: 7 · Confidence: 1_
