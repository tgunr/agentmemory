---
type: file_edit
title: Patched project-workspace-setup skill with iCloud/Nextcloud migration steps
description: Added a six-step migration procedure before "## Related Skills" in the skill file
resource: agentmemory://observation/obs_mwz7v1tu_c6d2c2232f31
tags: ["skill patching", "iCloud Drive project migration", "Nextcloud CloudStorage path", "rsync cross-volume copy", "SQLite project registry update", "projects.db", "project_folders", "git core.fsmonitor Samba rule", "file_edit"]
timestamp: 2026-11-27T16:49:27.042882+00:00
source: agentmemory
session_id: local-a1c8daa656ac76f7d4002dc0f4c350fa2cc704db0891fa8482711b69ef0eac5c
importance: 6
confidence: 1
---
# Summary

The project-workspace-setup skill was patched to add a detailed procedure for migrating projects whose paths live in iCloud (~/Library/Mobile Documents/com~apple~CloudDocs/...) or Nextcloud (~/Library/CloudStorage/Nextcloud-...) to /Volumes/projects. The procedure emphasizes rsync-copying rather than moving across volumes, verifying with diff, updating the SQLite registry, and gating deletion of the cloud copy on user confirmation. This prevents data loss from cross-volume mv operations and from cloud-sync propagating deletions.

## Facts
- Tool: skill_manage, action "patch" on skill named "project-workspace-setup"; result success with 1 operation applied and file_path null.
- New section "## Migrating iCloud/Nextcloud Projects to /Volumes/projects" inserted before "## Related Skills".
- Step 1: query ~/.hermes/projects.db with sqlite3 to find projects WHERE primary_path LIKE '%Mobile Documents%' OR primary_path LIKE '%CloudStorage%'.
- Step 2: copy with rsync -av --exclude '.DS_Store' --exclude '.icloud' from OLD_PATH to /Volumes/projects/PROJECT_NAME; explicitly warns NEVER to use mv across volumes from an SSH terminal (can delete source, leave destination empty/nested).
- Step 3: verify with diff -rq excluding .DS_Store and .icloud before touching the registry.
- Step 4: update both projects.primary_path and project_folders.path (WHERE is_primary = 1), plus any additional project_folders entries under the old cloud path.
- Step 5: git repo preserved by copy; verify core.fsmonitor false is set (Samba rule); init git if none existed.
- Step 6: archive/rename old cloud copy to <name>-migrated-YYYYMMDD only after confirming new location works (files readable, git status clean, brief accessible) and after confirming with the user, since cloud sync may propagate deletion to other devices.
- Skill instructs running this migration as part of setup flow whenever Step 2 (reconcile) finds an iCloud/Nextcloud path; do not silently leave the project pointing at a cloud folder.

## Concepts
- skill patching
- iCloud Drive project migration
- Nextcloud CloudStorage path
- rsync cross-volume copy
- SQLite project registry update
- projects.db
- project_folders
- git core.fsmonitor Samba rule
- workspace setup flow
- 云盘项目迁移

## Files
- `project-workspace-setup`
- `~/.hermes/projects.db`
- `/Volumes/projects`

_Importance: 6 · Confidence: 1_
