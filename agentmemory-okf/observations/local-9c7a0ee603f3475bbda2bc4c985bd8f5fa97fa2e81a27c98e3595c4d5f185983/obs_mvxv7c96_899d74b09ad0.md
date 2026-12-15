---
type: discovery
title: Shared Hermes Knowledge Skills Configuration
description: Discovery of cross-profile skill management for CNC/CAM
resource: agentmemory://observation/obs_mvxv7c96_899d74b09ad0
tags: ["shared skill directories", "Hermes profiles", "external_dirs configuration", "Vectric CAM", "CNC", "discovery"]
timestamp: 2026-11-01T13:27:36.897584+00:00
source: agentmemory
session_id: local-9c7a0ee603f3475bbda2bc4c985bd8f5fa97fa2e81a27c98e3595c4d5f185983
importance: 7
confidence: 1
---
# Summary

Searched session history to find how CNC/CAM knowledge bases are shared across different Hermes profiles. Discovered a shared external directory pattern used to provide unified skill sets to multiple profiles.

## Facts
- Shared skills are stored in `~/sources/hermes-knowledge/skills`
- Profiles `default`, `cc`, and `cnc` access these via `skills.external_dirs` in their respective `config.yaml`
- The skill set includes Vectric Aspire, VCarve, and CAM related documentation
- `.hermes/` and `.startup/` are tracked Git repositories

## Concepts
- shared skill directories
- Hermes profiles
- external_dirs configuration
- Vectric CAM
- CNC

## Files
- `~/sources/hermes-knowledge/skills`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/cnc/config.yaml`

_Importance: 7 · Confidence: 1_
