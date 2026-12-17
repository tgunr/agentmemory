---
type: discovery
title: Dotfile Management Skill Discovery
description: Understanding the dotfiles symlink and git workflow
resource: agentmemory://observation/obs_mxq1d391_47aaf000fa50
tags: ["dotfile management", "symlink resolution", "git workflow", "zsh alias pitfalls", "shell configuration", "discovery"]
timestamp: 2026-12-16T11:17:18.133259+00:00
source: agentmemory
session_id: local-d5953d25645d03840ded83b1b0a50ef3026e23744c6bae6e5c282f0e324b1353
importance: 7
confidence: 1
---
# Summary

The agent discovered the 'dotfile-management' skill, which outlines a specific workflow for managing user configurations. It emphasizes resolving symlinks to their real paths in ~/.startup/ before editing and committing changes via git to maintain consistency.

## Facts
- Dotfiles are managed via a git repository located at ~/.startup/
- Files in $HOME are symlinks pointing to the real files in ~/.startup/
- Mandatory workflow: Resolve symlinks using readlink, edit the real path in ~/.startup/, and commit changes to the git repo.
- Critical zsh pitfall: Aliases matching function names can cause silent parse errors during shell startup.
- Shell path warning: On macOS, SHELL should be /bin/zsh, not /usr/bin/zsh.

## Concepts
- dotfile management
- symlink resolution
- git workflow
- zsh alias pitfalls
- shell configuration

## Files
- `~/.startup/`

_Importance: 7 · Confidence: 1_
