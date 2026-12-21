---
type: CommandRun
title: Checked hf CLI location, version, and auth status
description: Terminal command run to inspect Hugging Face CLI installation
resource: agentmemory://observation/obs_mtomqlkc_2a716b41c14b
tags: ["Hugging Face CLI", "hf auth whoami", "pyenv shims", "CLI authentication", "commandrun"]
timestamp: 2026-09-05T17:01:18.629771+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

The user ran a terminal command to verify the Hugging Face CLI installation. The hf binary is a pyenv shim at /Users/davec/.pyenv/shims/hf. The --version flag is unsupported, but hf auth whoami successfully authenticated and returned the username tgunr, confirming Hugging Face CLI auth is configured.

## Facts
- hf CLI binary is located at /Users/davec/.pyenv/shims/hf (pyenv shim)
- hf --version is not supported; returns usage error "unrecognized arguments: --version"
- hf auth whoami returns username "tgunr"
- HF_HOME was set to /Volumes/AI/cache/huggingface for the auth check

## Concepts
- Hugging Face CLI
- hf auth whoami
- pyenv shims
- CLI authentication

## Files
- `/Users/davec/.pyenv/shims/hf`

_Importance: 3 · Confidence: 1_
