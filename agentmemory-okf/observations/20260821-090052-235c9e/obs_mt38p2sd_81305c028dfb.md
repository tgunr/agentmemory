---
type: CommandRun
title: Inspected Python virtual environment configuration
description: Terminal command to read pyvenv.cfg and list venv directory
resource: agentmemory://observation/obs_mt38p2sd_81305c028dfb
tags: ["Python virtual environment", "uv package manager", "pyvenv.cfg", "commandrun"]
timestamp: 2026-08-21T17:45:03.320244+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

Ran a terminal command to inspect the Python virtual environment configuration and directory structure. The output confirms a CPython 3.11.11 environment managed by uv 0.11.28 with system site packages excluded, indicating an isolated project environment.

## Facts
- Virtual environment located at /Users/davec/.hermes/hermes-agent/.venv/
- Python version: CPython 3.11.11
- Python home: /Users/davec/.local/share/uv/python/cpython-3.11.11-macos-aarch64-none/bin
- uv version: 0.11.28
- include-system-site-packages: false
- Venv directory contains: bin, CACHEDIR.TAG, lib, pyvenv.cfg

## Concepts
- Python virtual environment
- uv package manager
- pyvenv.cfg

## Files
- `/Users/davec/.hermes/hermes-agent/.venv/pyvenv.cfg`

_Importance: 2 · Confidence: 1_
