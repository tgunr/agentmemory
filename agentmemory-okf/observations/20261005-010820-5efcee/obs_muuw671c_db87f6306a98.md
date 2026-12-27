---
type: FileRead
title: zsh alias pitfalls reference document retrieved
description: skill_view for dotfile-management returned references/zsh-alias-pitfalls.md
resource: agentmemory://observation/obs_muuw671c_db87f6306a98
tags: ["zsh aliases", "dotfile management", "shell rc files", "alias/function name collision", "fileread"]
timestamp: 2026-10-05T06:51:42.238070+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the full contents of references/zsh-alias-pitfalls.md, a dotfile-management reference covering zsh alias hazards. It documents the alias-vs-function parsing collision that silently truncates rc files, malformed quoting that drops command portions, and verification commands using whence -w and $options[aliases]. No code changes were made; this is reference material for debugging zsh rc trees.

## Facts
- With setopt ALIASES (on by default in interactive zsh), aliases expand during parsing, not execution, so an alias name colliding with a function name rewrites the function definition textually and causes parse errors
- A collision silently aborts the sourced file, losing every function and hook defined after the offending line (e.g., j, jc, jco, chpwd hooks)
- Common collision names are plugin/tool names like jo, j, g, z, f; recommended fix is namespaced aliases such as hj or myj
- Doubled outer quotes in alias values are eaten by the shell, silently truncating the expansion (e.g., alias jo=''HERMES_HOME=~/jo hermes'' expands to a bare env assignment)
- whence -w distinguishes aliases from functions; command -v cannot; echo $options[aliases] reveals whether alias expansion is active

## Concepts
- zsh aliases
- dotfile management
- shell rc files
- alias/function name collision

## Files
- `references/zsh-alias-pitfalls.md`

_Importance: 4 · Confidence: 1_
