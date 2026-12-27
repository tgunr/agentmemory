---
type: CommandRun
title: Inspected pyenv/shell Python versions and QC temp files
description: Post-tool environment check for user davec
resource: agentmemory://observation/obs_muur0xcn_274b37f18184
tags: ["pyenv version management", "shell rc configuration", "zsh/bash startup files", "temporary QC scripts", "YAML profile configs", "commandrun"]
timestamp: 2026-10-05T04:27:38.324689+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 3
confidence: 1
---
# Summary

A terminal check ran /tmp/qc-shells.py and dumped leftover /tmp QC artifacts. It showed a split between system Python 3.9.6 in login zsh and pyenv-managed 3.13.2 via PYENV_VERSION, with pyenv configured in several rc files. The listing confirms temporary QC scripts and config profiles remain and are safe to remove.

## Facts
- The terminal command exited 0 after running /tmp/qc-shells.py and listing leftover /tmp QC artifacts.
- In login zsh, /usr/bin/python3 resolves to Python 3.9.6, while pyenv reports 3.13.2 via PYENV_VERSION and /Users/davec/.pyenv/shims/python3.
- PYENV_ROOT is /Users/davec/.pyenv in login zsh; pyenv version reports 3.13.2 (set by PYENV_VERSION environment variable).
- Shell rc files containing pyenv/PYENV references: .zshrc, .zshenv, and .bashrc; .zprofile, .bash_profile, and .profile had no pyenv/PYENV needles.
- Bash-side pyenv/python output was interleaved with shell startup lines, including 127.0.0.1 netmask, DISPLAY, and User startup complete, so those bash results are noisy.
- Leftover /tmp QC scripts include qc-apply-pin.py, qc-check.py, qc-dryrun-copy.yaml, qc-dryrun.py, qc-inventory.py, qc-postcheck.py, qc-pre.py, qc-seven-final.json, qc-seven.json, qc-seven.py, qc-seven2.py, qc-seven3.py, and qc-shells.py; the check labels these as safe to remove.
- /tmp/qc-pin-out contains profile-ai-config.yaml, profile-cc-config.yaml, profile-default-config.yaml, profile-designer-config.yaml, profile-ollama-config.yaml, profile-systems-config.yaml, profile-worker-config.yaml, and root-config.yaml.

## Concepts
- pyenv version management
- shell rc configuration
- zsh/bash startup files
- temporary QC scripts
- YAML profile configs

## Files
- `/tmp/qc-shells.py`
- `/tmp/qc-pin-out/profile-default-config.yaml`

_Importance: 3 · Confidence: 1_
