---
type: CommandRun
title: Inspect Python environments and PATH
description: Probe local pyenv versions, virtualenvs, and PATH entries
resource: agentmemory://observation/obs_mx99o6uf_9df7267a9c01
tags: ["Python environment discovery", "pyenv", "virtualenv", "PATH configuration", "macOS arm64 toolchain", "commandrun"]
timestamp: 2026-12-04T17:37:47.943126+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 3
confidence: 1
---
# Summary

Ran a one-line Python probe to enumerate available Python installations (pyenv, virtualenvs, PATH) before choosing an interpreter or environment. Results establish that only pyenv 3.12.3 and 3.13.2 are installed locally, with no user virtualenvs, while active interpreters come from Hermes-managed venvs and a bundled Python 3.14.9.

## Facts
- pyenv versions present: 3.12.3 and 3.13.2
- ~/.virtualenvs is empty (no virtualenvs listed)
- System is macOS arm64 (darwin-arm64 tool paths, Homebrew, miniconda)
- PATH includes managed venvs under /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/*/venv/bin and a bundled python at /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin
- PATH also includes ~/.pyenv/bin, conda base, ~/.local/bin, ~/.lmstudio/bin
- Command exited 0 in 139ms; auto-approved under saved "always" approval for script execution via -c flag

## Concepts
- Python environment discovery
- pyenv
- virtualenv
- PATH configuration
- macOS arm64 toolchain

_Importance: 3 · Confidence: 1_
