---
type: discovery
title: Created Debian Shell Administration Skill
description: New DevOps skill for managing pve.root shell configuration
resource: agentmemory://observation/obs_mrxhtwvh_cc37455b77a1
tags: ["zsh startup chain", "Linuxbrew", "Debian shell administration", "PATH management", "shell configuration", "discovery"]
timestamp: 2026-07-23T12:34:26.088674+00:00
source: agentmemory
session_id: 20260723_072250_21bfa7
importance: 7
confidence: 1
---
# Summary

A new specialized skill was created to document and manage the complex zsh startup chain and Linuxbrew integration for the pve.root Debian host. This prevents common errors like assuming bash or losing PATH settings due to ~/.zshrc overrides.

## Facts
- The root shell on pve.root is zsh, not bash.
- Shell config follows a nested hierarchy: ~/.zshrc -> ~/.startup/zsh/init.zsh -> ~/.startup/zsh/linux/init.zsh -> ~/.startup/zsh/root/init.zsh.
- Linuxbrew is located at /home/linuxbrew/.linuxbrew and owned by davec.
- Root requires specific HOMEBREW_* environment variables to use the shared Linuxbrew installation.
- ~/.zshrc can override PATH settings established earlier in the startup chain.

## Concepts
- zsh startup chain
- Linuxbrew
- Debian shell administration
- PATH management
- shell configuration

## Files
- `/Users/davec/.hermes/profiles/pveroot/skills/devops/debian-shell-administration/SKILL.md`

_Importance: 7 · Confidence: 1_
