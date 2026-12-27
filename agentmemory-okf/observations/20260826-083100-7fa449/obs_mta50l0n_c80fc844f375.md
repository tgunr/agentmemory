---
type: file_edit
title: Rename suspend script to mini-suspend and update state paths
description: Patch to /Users/davec/.hermes/scripts/mini-suspend.sh changed comments, usage names, and state flag paths.
resource: agentmemory://observation/obs_mta50l0n_c80fc844f375
tags: ["bash scripting", "memory optimization", "macOS GUI app termination", "Ollama", "file_edit"]
timestamp: 2026-08-26T13:36:24.931906+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 4
confidence: 1
---
# Summary

A patch renamed the suspend helper and related state and flag variables to use the mini-suspend naming. The change keeps the same runtime behavior but aligns the script, comments, and persisted state paths with the new name.

## Facts
- Edited file: /Users/davec/.hermes/scripts/mini-suspend.sh
- Patch replaced script name suspend-mini.sh with mini-suspend.sh in the header and usage comments.
- State file changed from $HOME/.hermes/suspend-mini-state.txt to $HOME/.hermes/mini-suspend-state.txt.
- Ollama flag changed from $HOME/.hermes/suspend-mini-ollama.flag to $HOME/.hermes/mini-suspend-ollama.flag.
- Script comments now reference /mini-restore instead of /resume-mini to restore GUI apps and Ollama if stopped.
- Default behavior: quit foreground GUI apps except Hermes and Finder; leave Ollama, TurboQuant-MLX, MacMLX, and background model servers running; --ollama stops Ollama for extra headroom; --dry-run prints the plan.

## Concepts
- bash scripting
- memory optimization
- macOS GUI app termination
- Ollama

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 4 · Confidence: 1_
