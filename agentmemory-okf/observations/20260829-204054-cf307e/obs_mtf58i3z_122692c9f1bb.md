---
type: CommandRun
title: Hermes profiles projects.db schema and project listing inspected
description: Terminal command in /Users/davec/.hermes listing projects.db files across profiles and querying main db
resource: agentmemory://observation/obs_mtf58i3z_122692c9f1bb
tags: ["SQLite database schema", "Hermes profiles", "project registry", "profili Hermes", "commandrun"]
timestamp: 2026-08-30T01:41:25.289809+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 4
confidence: 1
---
# Summary

A terminal command searched /Users/davec/.hermes for projects.db files, revealing one main database and nine profile-specific databases. The main projects.db schema was dumped along with all project records, showing five registered projects with their primary paths. This provides visibility into the Hermes project registry structure across profiles.

## Facts
- Found projects.db in ./projects.db and 9 profile subdirectories: personal, develop, ranch, shop, default, ai, cc, ollama, systems
- Main projects.db schema contains tables: projects, project_folders, project_meta, discovered_repos
- projects table columns: id TEXT PRIMARY KEY, slug TEXT NOT NULL UNIQUE, name TEXT NOT NULL, description TEXT, icon TEXT, color TEXT, board_slug TEXT, primary_path TEXT, created_at INTEGER NOT NULL, archived INTEGER NOT NULL DEFAULT 0
- Five projects in main db: WebSite (/Volumes/www), OpenWarp (/Users/davec/Work/openwarp), designs (/Users/davec/Work/designs), TurboQuant (/Users/davec/MCP_Local/turboquant-mlx-work), Leveler (/Volumes/projects/Epoxy/Leveler)
- discovered_repos table has a malformed CREATE TABLE with stray comma before TEXT NOT NULL DEFAULT 'default'

## Concepts
- SQLite database schema
- Hermes profiles
- project registry
- profili Hermes

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/profiles/personal/projects.db`
- `/Users/davec/.hermes/profiles/develop/projects.db`
- `/Users/davec/.hermes/profiles/ranch/projects.db`
- `/Users/davec/.hermes/profiles/shop/projects.db`
- `/Users/davec/.hermes/profiles/default/projects.db`
- `/Users/davec/.hermes/profiles/ai/projects.db`
- `/Users/davec/.hermes/profiles/cc/projects.db`
- `/Users/davec/.hermes/profiles/ollama/projects.db`
- `/Users/davec/.hermes/profiles/systems/projects.db`

_Importance: 4 · Confidence: 1_
