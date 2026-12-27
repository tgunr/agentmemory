---
type: CommandRun
title: Inspected Hermes profile project databases across four profiles
description: Ran terminal command to dump projects, meta, yaml counts, and sessions for personal/shop/default/cc
resource: agentmemory://observation/obs_muqnl8mx_988348326a1e
tags: ["SQLite database inspection", "Hermes profile projects.db", "session dump files", "repo_discovery_policy", "commandrun"]
timestamp: 2026-10-02T07:40:22.901211+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

A shell loop inspected four Hermes profiles, querying each projects.db SQLite database for projects and metadata, checking for a projects.yaml file and yaml module availability, and counting session files. Results show varying project counts per profile (0-20), with cc having the most projects and sessions, and the python yaml module missing everywhere. This reveals the local Hermes project registry structure and session storage layout.

## Facts
- Command iterated profiles: personal, shop, default, cc in ~/.hermes/profiles
- projects.db table schema: id, slug, name, board_slug, primary_path, archived
- project_meta contains active_id and repo_discovery_policy (enabled:true, exclude_paths:[], roots:[])
- python3 yaml module not installed (NO-YAML-MODULE) in all profiles
- personal: 2 projects (recipies, banking), 8 session dump files
- shop: 2 projects (3d-prints, 3d-prints-sharpwheel), 0 sessions, no projects.yaml
- default: 0 projects, 0 sessions, projects.yaml has 5 name entries
- cc: 20 projects including amsler-grid, uv, cnc, eufy, notes, tso, rotary; 10 sessions; projects.yaml has 9 entries
- cc active_id is p_27ecdbeb (epoxy); default active_id is p_ee2a7d4a (banking); shop active_id is p_0e700f3f

## Concepts
- SQLite database inspection
- Hermes profile projects.db
- session dump files
- repo_discovery_policy

## Files
- `~/.hermes/profiles/personal/projects.db`
- `~/.hermes/profiles/shop/projects.db`
- `~/.hermes/profiles/default/projects.db`
- `~/.hermes/profiles/cc/projects.db`
- `~/.hermes/profiles/personal/projects.yaml`
- `~/.hermes/profiles/default/projects.yaml`
- `~/.hermes/profiles/cc/projects.yaml`

_Importance: 4 · Confidence: 1_
