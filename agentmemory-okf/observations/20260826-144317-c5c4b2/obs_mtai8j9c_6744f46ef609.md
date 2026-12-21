---
type: discovery
title: Inspected Hermes SQLite project registry schema and rows
description: Queried /Users/davec/.hermes/profiles/ai/projects.db with execute_code
resource: agentmemory://observation/obs_mtai8j9c_6744f46ef609
tags: ["SQLite schema introspection", "Hermes profiles", "project registry", "project_folders", "discovered_repos", "filesystem paths", "discovery"]
timestamp: 2026-08-26T19:46:30.909596+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

The inspection mapped the Hermes profile's SQLite project registry and exposed four related tables. Eight project rows link slugs and IDs to primary filesystem paths, including duplicate agentmemory entries and TurboQuant at a separate location. This provides context for resolving project names and repository locations.

## Facts
- The SQLite database contains tables projects, project_folders, project_meta, and discovered_repos.
- projects columns are id, slug, name, description, icon, color, board_slug, primary_path, created_at, and archived.
- project_folders columns are project_id, path, label, is_primary, and added_at.
- project_meta columns are key and value.
- discovered_repos columns are root, label, last_seen, profile, and an additional unnamed TEXT column.
- projects has 8 rows, all archived=0, mapping slugs and project IDs to primary filesystem paths.
- Row ec1fdb9f-cab9-4471-8d89-33797906d1ca: slug agentmemory, name agentmemory, description AgentMemory service: session observation storage and sync, primary_path /Volumes/AI/agentmemory.
- Row af6ced27-f395-4664-8d3a-195913113ea1: slug EXO, name EXO, description EXO distributed inference cluster, primary_path /Volumes/AI/exo.
- Row a3db4080-5a4c-48f0-a513-c4a01de448ad: slug hermes, name Hermes, description Hermes Agent source tree, skills, profiles, gateway, primary_path /Users/davec/.hermes.
- Row 5c548c09-db7b-496b-999f-fbc6078f9274: slug mcp, name MCP, description MCP servers and bridges, primary_path /Users/davec/.hermes/profiles/ai/workspace/mcp.
- Row 94e106d3-b3aa-466d-b6a3-414a16e9788d: slug ollama, name Ollama, description Ollama model management and local LLM serving, primary_path /Volumes/AI/ollama.
- Row comfy: slug comfy, name Comfy, description ComfyUI workflows, image generation, and local Stable Diffusion pipeline management, icon telescope, color hsl(90 68% 58%), primary_path /Volumes/AI/Comfy.
- Row p_40415cbd: slug agentmemory-2, name agentmemory, no description, primary_path /Volumes/AI/agentmemory.
- Row p_daee2db0: slug turboquant, name TurboQuant, no description, primary_path /Users/davec/MCP_Local/turboquant-mlx.

## Concepts
- SQLite schema introspection
- Hermes profiles
- project registry
- project_folders
- discovered_repos
- filesystem paths

## Files
- `/Users/davec/.hermes/profiles/ai/projects.db`

_Importance: 5 · Confidence: 1_
