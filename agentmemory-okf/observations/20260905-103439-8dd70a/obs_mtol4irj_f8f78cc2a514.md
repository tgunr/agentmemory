---
type: discovery
title: Skill Discovery: dotfile-management
description: Documentation for managing symlinked dotfiles via ~/.startup/
resource: agentmemory://observation/obs_mtol4irj_f8f78cc2a514
tags: ["symlink resolution", "dotfile management", "git workflow", "shell configuration", "discovery"]
timestamp: 2026-09-05T16:16:08.956795+00:00
source: agentmemory
session_id: 20260905_103439_8dd70a
importance: 7
confidence: 1
---
# Summary

Discovered the dotfile-management skill which defines the protocol for modifying user shell configurations. It mandates resolving symlinks to the ~/.startup/ directory and committing changes to the local git repo to ensure persistence and version control.

## Facts
- Dotfiles in $HOME are symlinks to a git repository located at ~/.startup/
- Workflow requires resolving symlinks via readlink before editing
- Edits must be performed on the real path in ~/.startup/, not the symlink in $HOME
- Changes must be committed to the ~/.startup/ git repository after editing
- Shell configuration follows specific patterns (e.g., .zprofile vs .zshrc)

## Concepts
- symlink resolution
- dotfile management
- git workflow
- shell configuration

## Files
- `/Users/davec/.hermes/skills/productivity/dotfile-management/SKILL.md`

_Importance: 7 · Confidence: 1_
