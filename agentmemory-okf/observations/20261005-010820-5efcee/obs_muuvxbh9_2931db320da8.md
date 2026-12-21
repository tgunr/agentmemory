---
type: file_edit
title: Replace broken jo aliases with hj alias in zsh config
description: /Users/davec/.startup/zsh/darwin/aliases.zsh
resource: agentmemory://observation/obs_muuvxbh9_2931db320da8
tags: ["zsh aliases", "autojump jo() function conflict", "setopt ALIASES alias expansion before parse", "file_edit"]
timestamp: 2026-10-05T06:44:48.091178+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

A patch replaced two duplicate `jo` HERMES_HOME aliases in the darwin zsh aliases file with a single `hj` alias and comments explaining that `jo` conflicts with autojump's function definition under setopt ALIASES. The edit succeeded and modified /Users/davec/.startup/zsh/darwin/aliases.zsh.

## Facts
- Removed duplicate aliases: alias jo=''HERMES_HOME=~/jo hermes'' and alias jo='HERMES_HOME=~/jo hermes'
- Added alias hj='HERMES_HOME=~/jo hermes' with explanatory comments
- Reason: with setopt ALIASES, a `jo` alias breaks parsing of autojump's `jo()` function definition because alias expansion happens before parse
- Patch applied successfully; lint skipped for .zsh files

## Concepts
- zsh aliases
- autojump jo() function conflict
- setopt ALIASES alias expansion before parse

## Files
- `/Users/davec/.startup/zsh/darwin/aliases.zsh`

_Importance: 5 · Confidence: 1_
