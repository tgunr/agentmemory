---
type: CommandRun
title: Zsh probe script reveals autojump parse errors and function redefinitions
description: Verified autojump function definitions and existing shell aliases/functions
resource: agentmemory://observation/obs_muuv3d2l_c0fac89c2b99
tags: ["zsh shell configuration", "autojump integration", "shell function definition probing", "zsh parse error", "shell scripting verification", "commandrun"]
timestamp: 2026-10-05T06:21:30.474210+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

A zsh probe script was run to verify autojump function definitions and check for conflicting existing aliases or functions. It surfaced a parse error in autojump.zsh at line 85 near `()` and a bad option error in .zprobe.zsh, though the pipeline still exited with code 0. These errors indicate the autojump zsh integration or probe script has syntax/option issues that may prevent functions from loading correctly.

## Facts
- Probe script at /tmp/hermes-verify-aj/probe2.sh sourced zsh config and loaded autojump integration
- autojump.zsh line 85 produced a zsh parse error near `()`
- /Users/davec/.zprobe.zsh produced `print:1: bad option: -`
- x2 defined: n (not defined); existing jo, j, jc, jco reported values s/n/n/e respectively
- PROBE_FNDEF_OK foo=n and SOURCE_PROBE_DONE printed; exit code 0 despite errors

## Concepts
- zsh shell configuration
- autojump integration
- shell function definition probing
- zsh parse error
- shell scripting verification

## Files
- `/tmp/hermes-verify-aj/probe2.sh`
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`
- `/Users/davec/.zprobe.zsh`

_Importance: 5 · Confidence: 1_
