---
type: CommandRun
title: Viewed dotfile-management skill definition
description: skill_view tool retrieved the dotfile-management skill metadata and content
resource: agentmemory://observation/obs_mtolu6cl_1c9a7f399a22
tags: ["dotfiles", "symlinks", "git repo", "shell configuration", "~/.startup/", "commandrun"]
timestamp: 2026-09-05T16:36:05.919437+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

The skill_view tool was called to retrieve the dotfile-management skill definition. This skill governs how dotfiles (.zshrc, .zprofile, .bashrc, .gitconfig, etc.) are edited: symlinks in $HOME must be resolved before writing, edits go to the real path under ~/.startup/, and changes must be committed to the git repo. A linked reference covers uv shell alias patterns.

## Facts
- Skill name: dotfile-management, located at productivity/dotfile-management/SKILL.md
- Skill directory: /Users/davec/.hermes/skills/productivity/dotfile-management
- Dotfiles are managed via a git repo at ~/.startup/ with files in $HOME as symlinks to real counterparts under ~/.startup/
- Workflow: resolve symlinks before writing, write to real path under ~/.startup/, then commit changes with git
- Linked reference: references/uv-shell-aliases.md for Python workflow shell alias patterns
- Readiness status: available, no setup needed
- Category: productivity

## Concepts
- dotfiles
- symlinks
- git repo
- shell configuration
- ~/.startup/

## Files
- `productivity/dotfile-management/SKILL.md`
- `/Users/davec/.hermes/skills/productivity/dotfile-management/SKILL.md`

_Importance: 4 · Confidence: 1_
