---
type: Error
title: Memory capacity exceeded
description: Failed to add Hermes venv rotation instructions
resource: agentmemory://observation/obs_mwupcwso_39b03a72221c
tags: ["venv rotation", "site-packages persistence", "python sys.base_prefix", "pip --target", "error"]
timestamp: 2026-11-24T13:00:22.920519+00:00
source: agentmemory
session_id: 20260806_084129_e170ed
importance: 5
confidence: 1
---
# Summary

An attempt to record crucial information about Hermes venv rotation and persistent package installation failed due to memory constraints. The engine must perform a combined patch/add operation to prune old entries and free space.

## Facts
- Memory limit is 4,096 characters; current usage is 4,030 characters.
- The attempt to add 376 characters failed because it would exceed the limit by 313 characters.
- Hermes venv rotates every session with a new environment hash.
- Pip installs to site-packages (e.g., ezdxf) are lost on rotation.
- To persist installs, use: BASE=$(python3 -c 'import sys;print(sys.base_prefix)'); SITE=$(python3 -c 'import site;print(site.getsitepackages()[0])'); $BASE/bin/python3 -m pip install --target="$SITE" <pkg>

## Concepts
- venv rotation
- site-packages persistence
- python sys.base_prefix
- pip --target

_Importance: 5 · Confidence: 1_
