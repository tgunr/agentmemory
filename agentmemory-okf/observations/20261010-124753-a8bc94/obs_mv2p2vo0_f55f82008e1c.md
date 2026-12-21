---
type: file_edit
title: Patched project-workspace-setup skill: git init step + Samba/YAML gotchas
description: Two successful patches adding a git-initialization step and troubleshooting notes to the workspace setup skill
resource: agentmemory://observation/obs_mv2p2vo0_f55f82008e1c
tags: ["git init workflow", "core.fsmonitor builtin", "Samba/SMB shared volume", "projects.yaml registration", "YAML quoting validation", "skill patch", "project workspace setup", "initial commit", "file_edit"]
timestamp: 2026-10-10T17:55:19.629217+00:00
source: agentmemory
session_id: 20261010_124753_a8bc94
importance: 6
confidence: 1
---
# Summary

The project-workspace-setup skill was updated in two patches: a new Step 5 makes git repository initialization (init -b main, fsmonitor/untrackedCache/gc config, directory scaffold, initial commit of user material, registration in projects.yaml) part of the same pass as workspace setup, renumbering Domain Add-ons to Step 6. A new troubleshooting note documents Samba-specific pitfalls (use `core.fsmonitor builtin`, allow minutes for large `git add`) and projects.yaml validation failures caused by unquoted colons in notes strings.

## Facts
- Skill "project-workspace-setup" patched successfully with 2 operations (both returned success: true).
- New Step 5 "Initialize the git repo in the same pass": repo init is part of the scaffold workflow, not a follow-up; scaffold is not done until the tree is committed.
- Git init runs on the GUI-session path (same Samba write rule as Step 3): `cd /Volumes/projects/<PROJECT_NAME> && git init -b main`, then `git config core.fsmonitor builtin`, `git config core.untrackedCache true`, `git config gc.auto 256`, `mkdir -p work assets deliverables notes archive`, `git add -A`, `git commit -m "Initial commit: <what the project is>"`.
- Initial commit should include scaffold plus existing user files (designs, scripts, notes, sample files) with a body listing notable files; generated outputs are not committed.
- Matching a sibling repo's conventions counts as "the user's spec" for a shared-volume project family — read a sibling `.gitignore` before inventing a new policy.
- Register `path:` in `projects.yaml` (Step 2) in the same session so the repo is discoverable.
- Former Step 5 "Domain Add-ons" renumbered to Step 6.
- Plain `git config core.fsmonitor true` causes git to warn "remote repository ... is incompatible with fsmonitor" on every command over Samba; use `core.fsmonitor builtin`.
- On SMB, initial `git add` over hundreds of MB (2 GB real directories) is slow — can take minutes; let it finish rather than assuming it hung.
- Registering in `projects.yaml` via write_file/patch: the YAML validator rejects unquoted list items containing `: ` — quote any `notes:` string mentioning a filename with a colon.
- A failed YAML write is atomic (nothing changed) and returns the exact parse error line; fix quoting and retry the same patch.
- Timestamps for created/updated should be ISO format matching existing project entries.

## Concepts
- git init workflow
- core.fsmonitor builtin
- Samba/SMB shared volume
- projects.yaml registration
- YAML quoting validation
- skill patch
- project workspace setup
- initial commit

## Files
- `projects.yaml`
- `/Volumes/projects/<PROJECT_NAME>`

_Importance: 6 · Confidence: 1_
