---
type: Search
title: Search ~/.hermes for hierarchical/nested project patterns
description: Grep across the skills tree for project-folder hierarchy references
resource: agentmemory://observation/obs_mwuoxzm5_8b13b3190a7b
tags: ["projects.db schema", "project_folders", "nested projects", "project-folder hierarchy", "projects.yaml name-to-folder map", "slug as project key", "slash command context switching", "shared resolution module", "search"]
timestamp: 2026-11-24T12:48:46.733706+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 4
confidence: 1
---
# Summary

Searched the ~/.hermes skills tree for hierarchical/nested project concepts and found that Hermes models projects and folders relationally via projects.db (projects, project_folders, project_meta, discovered_repos) plus a canonical projects.yaml name→folder map. Relevant constraints surfaced: slug (not name) keys folder bindings and session scope, and context-switching slash commands must be backed by shared resolution logic that actually moves the working folder. This establishes the existing data model and conventions before any change to nested/hierarchical project support.

## Facts
- Tool: search_files with pattern "hierarchical|nested project|sub-project|project.*folder|folder.*project", path /Users/davec/.hermes, limit 40
- Returned total_count 25 matches, grouped by file path
- Matches indicate Hermes project data lives in <HERMES_HOME>/projects.db (per profile) with tables `projects`, `project_folders`, `project_meta`, `discovered_repos`
- project_folders has path-based dedup (INSERT OR REPLACE); projects uses id-based dedup (INSERT OR IGNORE)
- Project name → folder mapping is also expressed in `projects.yaml`, described as canonical for all project types
- _hermes/software-development/hermes-desktop/SKILL.md: projects are updated via UPDATE projects SET name=… (never `slug`, since slug keys folder bindings and session scope)
- Slash-command dispatch docs require a context-switching command (/projects-style) to actually move the working folder; resolution logic must be shared from one module (e.g. hermes_cli/projects_switch.py) across CLI mixin, client, and gateway handler
- Other unrelated hits: creative-ideation biomimicry, visual-design hierarchical-layers, swiftui-macos hierarchical styles

## Concepts
- projects.db schema
- project_folders
- nested projects
- project-folder hierarchy
- projects.yaml name-to-folder map
- slug as project key
- slash command context switching
- shared resolution module

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/references/projects-sidebar-grouping.md`
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/SKILL.md`
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/project-workspace-setup/SKILL.md`
- `/Users/davec/.hermes/skills/rare/session-transfer/references/bulk-profile-migration.md`
- `/Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`
- `/Users/davec/.hermes/skills/software-development/project-context/SKILL.md`

_Importance: 4 · Confidence: 1_
