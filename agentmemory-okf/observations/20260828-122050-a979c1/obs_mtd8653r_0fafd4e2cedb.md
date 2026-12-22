---
type: FileRead
title: Read project CLI command implementations (switch/detect/stats/export/session)
description: Reading /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py lines 451-591, covering command handlers for project switching, cwd detection, stats, export, and session link
resource: agentmemory://observation/obs_mtd8653r_0fafd4e2cedb
tags: ["Python CLI script", "JSON project registry", "case-insensitive path matching", "SMB mount path casing", "AGENTS.md discovery", "session linkage in registry", "datetime serialization for JSON", "fileread"]
timestamp: 2026-08-28T17:28:01.620927+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 3
confidence: 1
---
# Summary

Read a chunk of the projects.py CLI script covering the remaining command handlers after the main CRUD commands. These handlers define how the tool maps a working directory to a registered project and how session links are stored in the JSON registry, which is useful context for extending or debugging the skill's behavior.

## Facts
- cmd_switch(args, data) resolves a project via find_project(data, args.name), exits with error "project not found" if missing; reads p["path"], expands ~ with os.path.expanduser, validates the directory exists, then prints the expanded path and an "(AGENTS.md available: ...)" note if Project/AGENTS.md exists at that path.
- cmd_detect(args, data) walks data["projects"], skips entries without a path, resolves each path, and matches cwd using lowercased string comparison (cwd_lower == pp_lower or startswith(pp_lower + "/")) so case-preserving mounts such as SMB do not break Path.relative_to; candidates are sorted by descending stored path length and the best match prints name, description, and path.
- cmd_stats(args, data) counts projects by status (default "unknown") and by lowercased category (default "uncategorized"), printing total plus registry path, then grouped counts for active/paused/completed/archived and categories sorted by count descending.
- cmd_export(args, data) prints the whole registry as pretty JSON (json.dumps indent=2) with a default serializer that converts datetime to isoformat and any other object via str.
- cmd_link_session(args, data) looks up the project, ensures a "sessions" list exists, appends {"session_id": args.session_id, "linked": ISO UTC timestamp} plus optional "note", skips duplicates by session_id, updates project "updated" to "%Y-%m-%dT%H:%M:%SZ" and calls save_registry(args.registry_file, data).
- cmd_unlink_session(args, data) filters project["sessions"] to remove matching entries (read truncated mid-filter at line ~540).

## Concepts
- Python CLI script
- JSON project registry
- case-insensitive path matching
- SMB mount path casing
- AGENTS.md discovery
- session linkage in registry
- datetime serialization for JSON

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 3 · Confidence: 1_
