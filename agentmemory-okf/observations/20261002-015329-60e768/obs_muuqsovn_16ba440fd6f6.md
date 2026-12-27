---
type: discovery
title: Hermes config layering skill viewed
description: skill_view for hermes-config-layering describes profile config overlay architecture
resource: agentmemory://observation/obs_muuqsovn_16ba440fd6f6
tags: ["config layering", "deep merge", "profile inheritance", "hermes config architecture", "discovery"]
timestamp: 2026-10-05T04:21:14.094516+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 7
confidence: 1
---
# Summary

Viewed the hermes-config-layering skill which documents that Hermes currently treats each profile config as a standalone fork of DEFAULT_CONFIG, with no inheritance from a root global config. The skill proposes promoting ~/.hermes/config.yaml into a true base layer that named profiles deep-merge on top of, matching VS Code default < user < workspace layering, and outlines implementation changes to load_config() in hermes_cli/config.py.

## Facts
- Skill name: hermes-config-layering; description: Profile configs should overlay a global base, not fork it
- Tags: hermes, config, profiles, configuration, architecture
- Current architecture: get_config_path() in hermes_constants.py:1305 returns only the profile's own config.yaml under HERMES_HOME
- load_config() in hermes_cli/config.py deep-merges only DEFAULT_CONFIG and profile config.yaml; root ~/.hermes/config.yaml is NOT read as a base layer
- Root config is treated as an implicit default profile at the same level as profiles/<name>/config.yaml, not above it
- Each of 10 profiles carries a full standalone ~950-1080-line config.yaml; root model.default changes do not propagate to named profiles
- Proposed design: add ~/.hermes/config.yaml as a genuine base layer deep-merged under profiles/<name>/config.yaml overlay
- Implementation requires modifying load_config() in hermes_cli/config.py to load root config via get_hermes_root() then deep-merge profile over it
- Proposed escape hatch: profile-level _inherit_global: false (default true for new profiles, false on import/migration)
- Cache safety requirement: config resolved once at startup and memoized per home before conversation begins

## Concepts
- config layering
- deep merge
- profile inheritance
- hermes config architecture

## Files
- `hermes_constants.py`
- `hermes_cli/config.py`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/<name>/config.yaml`

_Importance: 7 · Confidence: 1_
