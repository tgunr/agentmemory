---
type: Observation
title: Viewed dotfile-management skill documentation
description: skill_view returned the SKILL.md for managing symlinked dotfiles via ~/.startup/ git repo
resource: agentmemory://observation/obs_mun0eork_91617f4f4290
tags: ["dotfile management", "symlink resolution", "git repo dotfiles", "shell configuration (.zshrc, .zprofile, .bashrc)", "observation"]
timestamp: 2026-09-29T18:28:07.515289+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 2
confidence: 1
---
# Summary

The agent viewed the dotfile-management skill, which documents how dotfiles (.zshrc, .zprofile, .bashrc, .gitconfig, etc.) are managed through a git repo at ~/.startup/ with symlinks in $HOME. The skill emphasizes resolving symlinks before editing, writing to real paths under ~/.startup/, and committing changes afterward. This matters because any future dotfile edits must follow this symlink-resolution workflow to avoid writing to the wrong location or creating duplicates.

## Facts
- Skill name: dotfile-management, category: productivity
- Dotfiles live in ~/.startup/ git repo and are symlinked into $HOME
- Workflow: resolve symlinks before writing, write to real path under ~/.startup/, then commit
- Skill path: productivity/dotfile-management/SKILL.md, dir: /Users/davec/.hermes/skills/productivity/dotfile-management
- Linked reference: references/uv-shell-aliases.md for Python workflow aliases (pip -> uv pip)
- Pitfalls include write_file following symlinks, duplicate dotfiles, shell startup order (.zprofile vs .zshrc), GUI apps not reading shell dotfiles, and verifying exports in a fresh login shell
- Readiness status: available, no setup needed

## Concepts
- dotfile management
- symlink resolution
- git repo dotfiles
- shell configuration (.zshrc, .zprofile, .bashrc)

## Files
- `/Users/davec/.hermes/skills/productivity/dotfile-management/SKILL.md`

_Importance: 2 · Confidence: 1_
