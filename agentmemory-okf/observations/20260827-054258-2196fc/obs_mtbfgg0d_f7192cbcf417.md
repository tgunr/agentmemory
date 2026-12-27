---
type: FileRead
title: Cross-Profile Skills skill document viewed
description: SKILL.md: cross-profile-skills v1.1.0 by davec
resource: agentmemory://observation/obs_mtbfgg0d_f7192cbcf417
tags: ["Hermes profiles", "cross-profile skills", "skills.external_dirs", "MCP servers configuration", "config shadowing", "hermes 技能共享", "fileread"]
timestamp: 2026-08-27T11:16:27.273244+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

Viewed the cross-profile-skills skill document, which documents sharing a single Hermes knowledge library across multiple profiles via external_dirs. It explains the architecture, setup steps, shadowing behavior, and clarifies that the global ~/.hermes/config.yaml (not per-profile config) is the live source of truth with 21 MCP servers versus 2-4 per profile.

## Facts
- Skill file: SKILL.md, name: cross-profile-skills, version: 1.1.0, author: davec
- Pattern shares one knowledge library across multiple Hermes profiles via skills.external_dirs, avoiding per-profile skills/ duplication
- Shared source lives at ~/sources/hermes-knowledge/skills/ with umbrella SKILL.md + references/ + optional templates/ and scripts/
- Each profile's config.yaml adds: skills.external_dirs: - ~/sources/hermes-knowledge/skills
- Global ~/.hermes/config.yaml is the desktop app source of truth (21 mcp_servers), not ~/.hermes/profiles/default/config.yaml
- Per-profile configs have 2-4 mcp_servers each and are NOT inherited from global
- Local skill versions shadow external ones; editable external skills propagate fixes across all profiles
- Also covers duplicating a profile's live config (global config.yaml mcp_servers + global skills/) into all other profiles

## Concepts
- Hermes profiles
- cross-profile skills
- skills.external_dirs
- MCP servers configuration
- config shadowing
- hermes 技能共享

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
