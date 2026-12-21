---
type: file_edit
title: Documented projects.py CLI pitfalls in SKILL.md
description: Updated skill notes with create and move behavior plus reconciliation steps
resource: agentmemory://observation/obs_mtd7aoth_38cc9b53fd98
tags: ["projects.py CLI", "filesystem relocation", "registry path tracking", "skill documentation", "file_edit"]
timestamp: 2026-08-28T17:03:34.178670+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 6
confidence: 1
---
# Summary

A patch appended critical operational notes to the projects skill about CLI behavior that can silently misplace files. The documentation explains how to nest existing folders exactly and how to recover from a move that reports success while stranding real files at the old location. These details prevent data loss and registry/disk mismatches in projects tooling.

## Facts
- scripts/verify_projects.py tests every profile copy of projects.py and reports per-profile pass/fail, catching stale or missing copies; run python3 scripts/verify_projects.py after changes to projects.py or after propagation.
- When create is given both --parent P and --path /exact/dir, the script discards --path and derives parent_path/_slug(name) in lowercase hyphenated form, so an existing mixed-case folder like Texas 3 Color becomes texas-3-color and real files are not touched.
- Correct pattern for nesting an existing folder exactly is create NAME --path /exact/existing/folder without --parent, then update NAME --parent P; update --parent without --path sets the parent link without moving the folder, preserving the exact path while nesting it.
- A move whose destination exists is refused by _relocate_disk, but the registry path is still updated to the empty destination, orphaning real files at the old location; show NAME may report the new path while files remain at the old path.
- Always reconcile after a move by listing both old and new paths; if real content is at the old path, move or merge files into the new path then remove the old directory, and never trust a move as succeeded without a disk check.

## Concepts
- projects.py CLI
- filesystem relocation
- registry path tracking
- skill documentation

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md`

_Importance: 6 · Confidence: 1_
