---
type: CommandRun
title: Created two Hermes projects for recipes and banking
description: Ran hermes project create for personal_recipies and personal_banking under default profile
resource: agentmemory://observation/obs_muqo1rjo_8dc6b3e02af1
tags: ["Hermes CLI project creation", "SQLite projects database", "commandrun"]
timestamp: 2026-10-02T07:53:13.906081+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

The user created two Hermes projects via the CLI: one for recipes pointing to /Users/davec/Documents/Recipes and one for banking pointing to /Users/davec/Documents/Finance/USAA. Both succeeded, and the projects database was inspected to confirm the entries.

## Facts
- Created project personal_recipies (ID p_4933fee3), slug personal_recipies, primary path /Users/davec/Documents/Recipes
- Created project personal_banking (ID p_c7914135), slug personal_banking, primary path /Users/davec/Documents/Finance/USAA
- Both commands used the default profile and exited with code 0
- Queried profiles/default/projects.db to list projects after creation

## Concepts
- Hermes CLI project creation
- SQLite projects database

## Files
- `profiles/default/projects.db`

_Importance: 5 · Confidence: 1_
