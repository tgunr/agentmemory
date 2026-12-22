---
type: subagent
title: Viewed dotfile-management skill documentation
description: skill_view tool returned skill details for dotfile-management
resource: agentmemory://observation/obs_muuw4smd_0d779e9640eb
tags: ["dotfile management", "symlink resolution", "git repo dotfiles", "shell configuration (.zshrc, .zprofile)", "launchctl setenv", "subagent"]
timestamp: 2026-10-05T06:50:36.899657+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 3
confidence: 1
---
# Summary

The agent retrieved the dotfile-management skill documentation, which defines how to manage symlinked dotfiles through a git repository at ~/.startup/. The skill emphasizes resolving symlinks before editing, writing to real paths under ~/.startup/, committing changes, and handling shell config and GUI app environment variable nuances.

## Facts
- Skill name: dotfile-management, category: productivity
- Dotfiles are managed via git repo at ~/.startup/, with symlinks in $HOME pointing to real files under ~/.startup/
- Workflow: resolve symlinks before writing, write to real path under ~/.startup/, then commit changes in ~/.startup/
- Skill file path: productivity/dotfile-management/SKILL.md at /Users/davec/.hermes/skills/productivity/dotfile-management/SKILL.md
- Linked reference: references/uv-shell-aliases.md for Python workflow shell aliases (e.g., pip to uv pip)
- Pitfalls include write_file symlink resolution surprises, duplicate dotfiles, shell startup order (.zprofile vs .zshrc), and GUI apps needing launchctl setenv instead of shell dotfiles

## Concepts
- dotfile management
- symlink resolution
- git repo dotfiles
- shell configuration (.zshrc, .zprofile)
- launchctl setenv

## Files
- `/Users/davec/.hermes/skills/productivity/dotfile-management/SKILL.md`

_Importance: 3 · Confidence: 1_
