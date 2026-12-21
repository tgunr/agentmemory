---
type: CommandRun
title: zsh jo alias definitions found in two config copies
description: Probe of HERMES_HOME jo alias in zsh startup files
resource: agentmemory://observation/obs_muuv75oq_30ba47ea1a2c
tags: ["zsh aliases", "shell configuration", "HERMES_HOME", "hermes CLI", "worktree", "commandrun"]
timestamp: 2026-10-05T06:24:27.527276+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

A probe script checked how the jo alias is defined in zsh configuration. It found duplicate jo alias definitions in two copies of zsh/darwin/aliases.zsh, at lines 88 and 90, both setting HERMES_HOME=~/jo and invoking hermes. The output stopped before reporting any standalone alias file search results, so further inspection may be needed.

## Facts
- The probe command exited with code 0.
- The reported alias definition was HERMES_HOME=~/jo hermes.
- The command piped output through head -25; the displayed output ended after a heading for a standalone alias file search.
- Grep found four jo alias definitions across two zsh/darwin/aliases.zsh files.
- In /Users/davec/.startup/.kilo/worktrees/sumptuous-rhodium/zsh/darwin/aliases.zsh, line 88 contains alias jo=''HERMES_HOME=~/jo hermes'' and line 90 contains alias jo='HERMES_HOME=~/jo hermes'.
- In /Users/davec/.startup/zsh/darwin/aliases.zsh, line 88 contains alias jo=''HERMES_HOME=~/jo hermes'' and line 90 contains alias jo='HERMES_HOME=~/jo hermes'.

## Concepts
- zsh aliases
- shell configuration
- HERMES_HOME
- hermes CLI
- worktree

## Files
- `/tmp/hermes-verify-aj/probe5.sh`
- `/Users/davec/.startup/.kilo/worktrees/sumptuous-rhodium/zsh/darwin/aliases.zsh`
- `/Users/davec/.startup/zsh/darwin/aliases.zsh`

_Importance: 5 · Confidence: 1_
