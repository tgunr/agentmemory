---
type: discovery
title: Hermes config layering: global base with profile overlays
description: Skill documents current Hermes profile config behavior and proposed deep-merge design.
resource: agentmemory://observation/obs_mta0rpwm_39c27126c7b7
tags: ["Hermes config layering", "profile inheritance", "recursive deep merge", "config.yaml layering", "HERMES_HOME", "load_config caching and memoization", "VS Code global/user/workspace config analogy", "backward-compatible profile migration", "discovery"]
timestamp: 2026-08-26T11:37:32.899644+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 8
confidence: 1
---
# Summary

The skill clarifies that Hermes currently treats each named profile as a standalone config and does not inherit from the root config. It proposes promoting root ~/.hermes/config.yaml to a base layer deep-merged beneath each profile overlay, with an opt-out for existing standalone profiles.

## Facts
- Skill hermes-config-layering v1.0.0 by davec (MIT) targets Linux/macOS/Windows and describes profiles as overlays on a global base, not forks.
- Current verified architecture: a named profile sets HERMES_HOME=~/.hermes/profiles/<name>; get_config_path in hermes_constants.py:1305 returns get_hermes_home()/config.yaml, so only that profile file is used.
- load_config in hermes_cli/config.py deep-merges exactly two layers: hardcoded DEFAULT_CONFIG with the profile's config.yaml; there is no read of root ~/.hermes/config.yaml as a base.
- Root ~/.hermes/config.yaml is the implicit default profile at the same level as profiles/<name>/config.yaml, not above it.
- Each of 10 profiles (ai, cc, develop, ollama, personal, ranch, shop, systems, default, plus root) carries a full ~950-1080-line config.yaml; changing root model.default does not propagate, and profiles/ollama/config.yaml has its own model and providers blocks forked from root.
- Proposed design: DEFAULT_CONFIG <- root ~/.hermes/config.yaml <- profiles/<name>/config.yaml, with recursive deep merge key-by-key and profile winning; ollama_num_ctx can be inherited while model.default/provider/base_url override.
- Implementation: change load_config() in hermes_cli/config.py to load root via get_hermes_root() in profile mode (HERMES_HOME parent's parent when under profiles/) then deep-merge profile over it; guard root-profile mode without a profiles/ parent to avoid double-loading.
- Use recursive deep merge, not shallow replace, reusing _deep_merge if present; add profile-level _inherit_global: false escape hatch, default true for new profiles and false on profile import/migration for backward compatibility.
- Cache safety is marked HARD: config is resolved once at startup and memoized per home before any conversation begins.

## Concepts
- Hermes config layering
- profile inheritance
- recursive deep merge
- config.yaml layering
- HERMES_HOME
- load_config caching and memoization
- VS Code global/user/workspace config analogy
- backward-compatible profile migration

## Files
- `hermes_constants.py`
- `hermes_cli/config.py`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`

_Importance: 8 · Confidence: 1_
