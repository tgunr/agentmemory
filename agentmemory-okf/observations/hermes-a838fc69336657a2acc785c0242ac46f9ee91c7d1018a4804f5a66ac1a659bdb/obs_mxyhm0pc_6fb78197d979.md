---
type: conversation
title: Correcting folder assignment for a Hermes project
description: User asked how to fix wrong folder assigned to a project
resource: agentmemory://observation/obs_mxyhm0pc_6fb78197d979
tags: ["Hermes project CLI folder management", "hermes project remove-folder add-folder set-primary", "per-profile projects.db and HERMES_HOME", "conversation"]
timestamp: 2026-12-22T09:14:18Z
source: agentmemory
session_id: hermes-a838fc69336657a2acc785c0242ac46f9ee91c7d1018a4804f5a66ac1a659bdb
importance: 5
confidence: 1
---
# Summary

The user asked how to correct the folder assigned to a project in the Hermes desktop tool. The answer explains that the desktop UI cannot edit folder paths in-place, so the fix is to use the `hermes project` CLI to remove the wrong folder and add the right one, optionally changing the primary folder. The procedure was verified on a throwaway HERMES_HOME to avoid touching real data.

## Facts
- The Hermes desktop project dialog only edits the project name and adds folders; there is no in-place edit field for an existing project's folder path.
- To correct a wrong folder, remove it with `hermes project remove-folder <slug> <path>` and add the correct one with `hermes project add-folder <slug> <path> [--label <label>] [--primary]`.
- The CLI takes an id or slug, not the display name; use `hermes project list` to get the slug.
- Primary folder can be changed with `hermes project set-primary <slug> <path>` if the path is already a folder of the project.
- For non-default profiles, use `-p <profile>` or set `HERMES_HOME`, since projects.db is per profile.
- Verified end-to-end using a throwaway HERMES_HOME with create, remove-folder, add-folder, and set-primary commands.

## Concepts
- Hermes project CLI folder management
- hermes project remove-folder add-folder set-primary
- per-profile projects.db and HERMES_HOME

## Files
- `projects.db`

_Importance: 5 · Confidence: 1_
