---
type: CommandRun
title: Inspected Hermes virtual environment directory structure
description: Terminal command probing installs, environments, and venv config
resource: agentmemory://observation/obs_mur9bz8x_d2fb616ce4f5
tags: ["Hermes virtual environment", "venv", "pyvenv.cfg", "Python 3.14.7", "commandrun"]
timestamp: 2026-10-02T17:49:02.383050+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

A terminal command explored the Hermes-managed Python virtual environment layout to verify venv existence, Python version, and whether stable paths or symlinks point to the environment. It confirmed one install hash and one environment hash, with pyvenv.cfg indicating a real venv backed by Python 3.14.7 from a Hermes toolchain home directory.

## Facts
- Single Hermes install exists: 977a2b64e85cdb79
- Single environment under that install: 19ec23bd331c4f55a444aa2ba4fad79b
- venv directory confirmed at /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b
- pyvenv.cfg shows home = /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin
- venv Python version_info = 3.14.7
- No evidence of a "current" symlink or HERMES env var was produced by the command

## Concepts
- Hermes virtual environment
- venv
- pyvenv.cfg
- Python 3.14.7

## Files
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b/venv/pyvenv.cfg`

_Importance: 4 · Confidence: 1_
