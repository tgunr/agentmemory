---
type: file_edit
title: Refactor zsh completion for m2n command
description: Improving m2n completion using native zsh completion functions
resource: agentmemory://observation/obs_mtol50xw_f7eca662213b
tags: ["zsh completion", "compdef", "_describe", "shell scripting", "file_edit"]
timestamp: 2026-09-05T16:16:32.474109+00:00
source: agentmemory
session_id: 20260905_103439_8dd70a
importance: 5
confidence: 1
---
# Summary

The user refactored the completion logic for the m2n utility in their zsh configuration. This replaces a rudimentary string-based completion with the more robust zsh completion system (_describe and compdef).

## Facts
- Replaced manual bash-style compgen logic with zsh-native _describe function
- Converted opts string to a zsh array
- Updated 'complete' to 'compdef' for proper zsh integration
- The completion now targets mount2native, m2n, and m2n-path commands

## Concepts
- zsh completion
- compdef
- _describe
- shell scripting

## Files
- `/Users/davec/.startup/zsh/darwin/init.zsh`

_Importance: 5 · Confidence: 1_
