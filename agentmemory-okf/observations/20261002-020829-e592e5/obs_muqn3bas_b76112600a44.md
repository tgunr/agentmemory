---
type: CommandRun
title: Inspected Hermes project profiles and session counts
description: Command checked projects.db, sessions, and projects.yaml for personal, shop, and ranch profiles
resource: agentmemory://observation/obs_muqn3bas_b76112600a44
tags: ["SQLite schema mismatch", "Hermes profiles", "YAML project registry", "session directories", "commandrun"]
timestamp: 2026-10-02T07:26:26.546678+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 2
confidence: 1
---
# Summary

A terminal command inspected three Hermes profiles for project databases, session counts, and project YAML. The SQLite schema query failed for all profiles because the projects table lacks a path column, but the personal profile still reveals one active recipes project and 8 sessions; shop and ranch have no sessions or YAML projects. This clarifies that project registration may live in YAML rather than the queried database schema.

## Facts
- Command looped over personal, shop, and ranch profiles and queried each projects.db using select id,name,path from projects; all three queries failed with SQL parse error: no such column: path.
- Session directory counts were personal 8, shop 0, and ranch 0.
- personal/projects.yaml defines one active project named recipes at /Users/davec/Documents/recipes, described as Recipe collection and meal planning project, with project_order listing recipes.
- recipes notes include migration of 6 legacy recipe files (RTF, RTFD, PDF, webloc) to markdown with frontmatter, ingredients, and instructions, and updating Smoked Pork and Beans category from Beans to Dinner.
- shop/projects.yaml and ranch/projects.yaml are empty.
- Command exited with code 0 despite the SQL errors.

## Concepts
- SQLite schema mismatch
- Hermes profiles
- YAML project registry
- session directories

## Files
- `~/.hermes/profiles/personal/projects.db`
- `~/.hermes/profiles/personal/sessions`
- `~/.hermes/profiles/personal/projects.yaml`
- `~/.hermes/profiles/shop/projects.db`
- `~/.hermes/profiles/shop/sessions`
- `~/.hermes/profiles/shop/projects.yaml`
- `~/.hermes/profiles/ranch/projects.db`
- `~/.hermes/profiles/ranch/sessions`
- `~/.hermes/profiles/ranch/projects.yaml`

_Importance: 2 · Confidence: 1_
