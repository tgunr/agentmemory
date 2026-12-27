---
type: CommandRun
title: Listed symlinks in /home/davec home directory
description: Terminal command: ls -la | grep symlinks, plus directory checks for Work/Desktop/Documents/sources
resource: agentmemory://observation/obs_mxykobfz_eec1659f05d4
tags: ["symbolic links", "dotfiles management", "home directory structure", "commandrun"]
timestamp: 2026-12-22T10:40:04.079259+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A terminal command enumerated symbolic links in the user's home directory /home/davec, revealing a heavily symlinked dotfiles setup where most configuration files redirect to a .startup/ directory. Several symlinks point to external volumes and paths (/beta, /alpha, /Volumes). The command also attempted to stat Work, Desktop, Documents, and sources directories, but output was truncated before those results were visible.

## Facts
- Tool: terminal, duration: 149ms, status: ok, no error
- Command listed symlinks in /home/davec via ls -la | grep "^l" | head -40
- Many symlinks point to .startup/ directory (agents.config.json, .bashrc, .claude, .gitconfig, .emacs.d, hooks, etc.)
- Key external symlinks: 3cl -> /beta/3cl, bbctrl-firmware -> Work/bbctrl-firmware, Darwin -> Sources/Darwin/, data -> /alpha/data, factorwork -> /alpha/sources/FactorWork, design -> /Volumes/design, drop -> /Volumes/alpha/drop
- Command also checked directories: /home/davec/Work, /home/davec/Desktop, /home/davec/Documents, /home/davec/sources
- Output was truncated at 13 chars remaining in the visible symlink list

## Concepts
- symbolic links
- dotfiles management
- home directory structure

## Files
- `/home/davec`
- `/home/davec/.startup`

_Importance: 3 · Confidence: 1_
