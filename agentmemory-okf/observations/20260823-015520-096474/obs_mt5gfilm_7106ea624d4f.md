---
type: discovery
title: Hermes SSH Terminal Configuration Guide
description: Documentation for configuring remote SSH terminal backend
resource: agentmemory://observation/obs_mt5gfilm_7106ea624d4f
tags: ["SSH backend configuration", "environment variables", "bash login shell", "shell initialization scripts", "bashrc shell guarding", "discovery"]
timestamp: 2026-08-23T06:57:06.533850+00:00
source: agentmemory
session_id: 20260823_015520_096474
importance: 5
confidence: 1
---
# Summary

Discovered a specialized skill documentation for troubleshooting the Hermes SSH terminal backend. It highlights a common mistake where users attempt to configure SSH via config.yaml instead of the required .env file, and explains how shell initialization errors in .bashrc can pollute command output.

## Facts
- SSH backend configuration must use environment variables in ~/.hermes/.env, NOT YAML in ~/.hermes/config.yaml.
- Required env vars: TERMINAL_SSH_HOST, TERMINAL_SSH_USER, TERMINAL_SSH_KEY, and TERMINAL_SSH_PORT.
- Changes to .env require a full Hermes restart to take effect.
- Zsh-specific syntax in remote ~/.bashrc (e.g., pyenv virtualenv-init) causes syntax errors in the bash login shell used by Hermes.
- Fix for .bashrc involves guarding zsh-only commands with a shell check: case "$SHELL" in *zsh) ... esac.

## Concepts
- SSH backend configuration
- environment variables
- bash login shell
- shell initialization scripts
- bashrc shell guarding

## Files
- `~/.hermes/.env`
- `~/.hermes/config.yaml`
- `~/.bashrc`

_Importance: 5 · Confidence: 1_
