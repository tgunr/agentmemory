---
type: CommandRun
title: Listed files in all Hermes profiles
description: Inspected ~/.hermes/profiles for ai, cc, default, designer, ollama, personal, ranch, shop, systems
resource: agentmemory://observation/obs_muqmh28d_29cf35a296f3
tags: ["Hermes profiles", "profile directory structure", "config backups", "state.db migration", "commandrun"]
timestamp: 2026-10-02T07:09:08.362995+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

Ran a loop to list directory contents of all Hermes profiles to understand their structure and contents. The profiles share a common layout with SOUL.md, config.yaml, state databases, sessions, skills, and memories, with some profile-specific artifacts like migration backups and gateway state. Output truncation prevented full visibility into ranch, shop, and systems profiles.

## Facts
- Nine profiles inspected: ai, cc, default, designer, ollama, personal, ranch, shop, systems
- Each profile contains SOUL.md, config.yaml, state.db, sessions, skills, memories, hooks, plugins, and other runtime artifacts
- cc profile has extra migration artifacts: projects.db.pre-cnc-migration.bak and state.db.pre-cnc-migration.bak
- designer profile includes profile.yaml and quarantine/fts-rebuild lock files
- ollama profile includes gateway, gateway_state.json, and verification_evidence.db
- Output was truncated before full ranch/shop/systems listings
- Multiple config.yaml backups present across profiles (agentmemory-fix, shellinit, optimize, tqfix, dated backups)

## Concepts
- Hermes profiles
- profile directory structure
- config backups
- state.db migration

## Files
- `~/.hermes/profiles`

_Importance: 3 · Confidence: 1_
