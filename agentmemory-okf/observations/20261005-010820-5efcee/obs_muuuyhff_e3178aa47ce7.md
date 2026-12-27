---
type: CommandRun
title: zsh bisect script verifies rc sourcing and autojump functions
description: Ran /tmp/hermes-verify-aj/bisect3.sh to debug zsh configuration chain
resource: agentmemory://observation/obs_muuuyhff_e3178aa47ce7
tags: ["zsh configuration", "sheldon plugin manager", "autojump", "shell bisect debugging", "commandrun"]
timestamp: 2026-10-05T06:17:42.839367+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

A terminal command executed a bisect verification script on the user's zsh configuration. It confirmed ~/.zshrc symlinks into ~/.startup/.zshrc, sheldon sources plugins exactly once in the rc chain, and the first source defines the autojump functions j, jc, jo, and jco with the autojump_chpwd hook.

## Facts
- /Users/davec/.zshrc is a symlink to .startup/.zshrc
- sheldon line appears once at /Users/davec/.startup/.zshrc:506: eval "$(sheldon source)"
- first source defines 4 functions: j, jc, jo, jco
- chpwd hook is autojump_chpwd

## Concepts
- zsh configuration
- sheldon plugin manager
- autojump
- shell bisect debugging

## Files
- `/tmp/hermes-verify-aj/bisect3.sh`
- `/Users/davec/.zshrc`
- `/Users/davec/.startup/.zshrc`

_Importance: 5 · Confidence: 1_
