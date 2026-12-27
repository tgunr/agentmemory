---
type: FileRead
title: cross-profile-skills skill definition viewed
description: skill_view tool retrieved the cross-profile-skills skill (v1.1.0 by davec)
resource: agentmemory://observation/obs_mtbfhjvn_17495d9012aa
tags: ["Hermes profiles", "skills.external_dirs", "cross-profile knowledge sharing", "umbrella skills", "compartilhamento de conhecimento entre perfis Hermes", "fileread"]
timestamp: 2026-08-27T11:17:18.936097+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full content of the cross-profile-skills skill, which documents how to share one knowledge library across multiple Hermes profiles without duplicating content. It covers setup steps, the external_dirs config pattern, shadowing behavior, and the distinction between global and per-profile config.

## Facts
- Skill name: cross-profile-skills, version 1.1.0, author davec
- Purpose: share a single knowledge/skill library across multiple Hermes profiles via skills.external_dirs
- Shared source directory: ~/sources/hermes-knowledge/skills/
- Global config ~/.hermes/config.yaml is the source of truth for the desktop app, not profiles/default/config.yaml
- Local skill shadows external skill with the same name; missing external dirs are ignored silently
- Configuration pattern: skills.external_dirs: [~/sources/hermes-knowledge/skills] in each profile's config.yaml
- Tags: hermes, profiles, skills, cross-profile, knowledge-base, mcp

## Concepts
- Hermes profiles
- skills.external_dirs
- cross-profile knowledge sharing
- umbrella skills
- compartilhamento de conhecimento entre perfis Hermes

## Files
- `~/.hermes/config.yaml`
- `~/sources/hermes-knowledge/skills/`

_Importance: 5 · Confidence: 1_
