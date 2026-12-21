---
type: CommandRun
title: autojump.zsh parse error still reproduces in interactive zsh
description: Diagnostic shell script investigating autojump/sheldon/zsh startup error
resource: agentmemory://observation/obs_muqp2isw_eb1bed6257ae
tags: ["zsh parse error", "autojump", "sheldon plugin manager", "shell dotfiles", "commandrun"]
timestamp: 2026-10-02T08:21:48.845652+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 5
confidence: 1
---
# Summary

A diagnostic shell script investigated a recurring zsh parse error tied to autojump. It found the autojump repository cloned under sheldon's repos directory, but no sheldon entry or shell rc file references it. Despite all sheldon entry files passing syntax checks, an interactive zsh shell still emits "autojump.zsh:85: parse error near `()'", indicating autojump.zsh is being sourced from a location not yet identified.

## Facts
- autojump repo cloned at /Users/davec/.local/share/sheldon/repos/github.com/wting/autojump with 20+ files including bin/autojump.zsh
- No sheldon entries reference autojump (ls/grep of ~/.local/share/sheldon/entries/ returned empty)
- No zshrc/zshenv/zprofile/zlogin reference autojump
- Interactive shell `env -i HOME="$HOME" TERM=xterm /bin/zsh -ic 'true'` still emits: autojump.zsh:85: parse error near `()'
- All sheldon entry files under ~/.local/share/sheldon/entries/* pass `zsh -n` syntax check
- Parse error originates from the autojump repo file bin/autojump.zsh line 85, sourced from an undiscovered location

## Concepts
- zsh parse error
- autojump
- sheldon plugin manager
- shell dotfiles

## Files
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`
- `/Users/davec/.local/share/sheldon/entries/`
- `/Users/davec/.zshrc`

_Importance: 5 · Confidence: 1_
