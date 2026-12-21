---
type: CommandRun
title: Inspected Hermes projects.db across profiles and root
description: Terminal command listing profile databases and querying root project metadata
resource: agentmemory://observation/obs_mthla0ip_41e3313ededa
tags: ["SQLite database", "project folder tracking", "Hermes profiles", "repo discovery policy", "commandrun"]
timestamp: 2026-08-31T18:46:02.013570+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

The command inspected the Hermes project database layout, listing per-profile SQLite databases and querying the root database for project folders and metadata. It revealed that /Users/davec/Work/designs (p_f23c1670) is the active project and that repository discovery is currently disabled. This establishes the project tracking structure used by the Hermes tool across multiple profiles.

## Facts
- Nine profile projects.db files exist under ~/.hermes/profiles/ (ai, cc, default, develop, ollama, personal, ranch, shop, systems)
- Root database at /Users/davec/.hermes/projects.db is 45056 bytes, owned by davec:staff
- Five project folders are recorded, with p_f23c1670|/Users/davec/Work/designs marked active (flag 1)
- Active project ID is p_f23c1670; repo_discovery_policy is disabled with empty exclude_paths and roots
- Other tracked folders include /Volumes/www, /Volumes/www/html, /Volumes/design, /Users/davec/Work/openwarp, /Users/davec/MCP_Local/turboquant-mlx-work, /Volumes/projects/Epoxy/Leveler

## Concepts
- SQLite database
- project folder tracking
- Hermes profiles
- repo discovery policy

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/profiles/ai/projects.db`
- `/Users/davec/.hermes/profiles/cc/projects.db`
- `/Users/davec/.hermes/profiles/default/projects.db`
- `/Users/davec/.hermes/profiles/develop/projects.db`
- `/Users/davec/.hermes/profiles/ollama/projects.db`
- `/Users/davec/.hermes/profiles/personal/projects.db`
- `/Users/davec/.hermes/profiles/ranch/projects.db`
- `/Users/davec/.hermes/profiles/shop/projects.db`
- `/Users/davec/.hermes/profiles/systems/projects.db`

_Importance: 3 · Confidence: 1_
