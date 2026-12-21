---
type: FileRead
title: Read ~/.zprofile: Hermes Agent adds ~/.local/bin to PATH
description: Verified shell profile puts ~/.local/bin ahead on PATH
resource: agentmemory://observation/obs_mtg5yo8e_ff6edcd71c10
tags: ["zsh profile configuration", "PATH environment variable", "~/.local/bin user binaries", "Hermes Agent", "fileread"]
timestamp: 2026-08-30T18:49:32.460099+00:00
source: agentmemory
session_id: 20260830_134705_605a0b
importance: 2
confidence: 1
---
# Summary

Read the user's ~/.zprofile to confirm shell startup environment configuration. It contains only the Hermes Agent PATH export prepending $HOME/.local/bin, meaning binaries installed in ~/.local/bin (e.g., Hermes Agent tooling) are resolvable in zsh login shells. Useful context for future PATH/executable-not-found diagnostics.

## Facts
- ~/.zprofile is 3 lines / 88 bytes, not truncated
- Line 2 comment: "# Hermes Agent — ensure ~/.local/bin is on PATH"
- Line 3: export PATH="$HOME/.local/bin:$PATH"
- File contains no other exports, aliases, or secrets

## Concepts
- zsh profile configuration
- PATH environment variable
- ~/.local/bin user binaries
- Hermes Agent

## Files
- `~/.zprofile`

_Importance: 2 · Confidence: 1_
