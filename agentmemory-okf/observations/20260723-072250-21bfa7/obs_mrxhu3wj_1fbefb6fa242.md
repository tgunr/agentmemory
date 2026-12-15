---
type: file_write
title: Documented pve.root shell configuration
description: Recording shell startup chain and PATH resolution for Debian environment
resource: agentmemory://observation/obs_mrxhu3wj_1fbefb6fa242
tags: ["zsh startup sequence", "PATH environment variable", "Linuxbrew", "shell configuration", "Debian shell administration", "file_write"]
timestamp: 2026-07-23T12:34:35.198802+00:00
source: agentmemory
session_id: 20260723_072250_21bfa7
importance: 5
confidence: 1
---
# Summary

Created a reference document detailing the ZSH startup sequence and PATH hierarchy for the pve.root Debian environment. This ensures future sessions correctly handle Linuxbrew integration and avoid incorrect macOS-specific path overrides.

## Facts
- Root shell is /usr/bin/zsh
- Startup chain: /root/.zshrc -> /root/.startup/zsh/init.zsh -> /root/.startup/zsh/linux/init.zsh -> /root/.startup/zsh/root/init.zsh
- Linuxbrew is located at /home/linuxbrew/.linuxbrew/bin/brew
- Corrected a PATH conflict where macOS brew paths were overwriting Debian/Linuxbrew paths
- Final PATH includes /home/linuxbrew/.linuxbrew/bin and /home/davec/.opencode/bin

## Concepts
- zsh startup sequence
- PATH environment variable
- Linuxbrew
- shell configuration
- Debian shell administration

## Files
- `references/pve-root-shell-config.md`

_Importance: 5 · Confidence: 1_
