---
type: Observation
title: Memory Update: Hermes Venv Management
description: Updating environment handling and removing outdated LLM/API info
resource: agentmemory://observation/obs_mwupd40v_d10fde97255b
tags: ["virtual environment rotation", "pip --target", "Hermes venv", "ephemeral environments", "observation"]
timestamp: 2026-11-24T13:00:32.287149+00:00
source: agentmemory
session_id: 20260806_084129_e170ed
importance: 5
confidence: 1
---
# Summary

The agent updated the long-term memory to reflect the ephemeral nature of the Hermes virtual environment. It replaced obsolete LLM and API credentials with a specific procedure for installing Python packages that survive environment rotation.

## Facts
- Hermes venv rotates every session, resulting in new environment hashes.
- Pip installs in Hermes venv are lost upon rotation.
- To persist packages, use the base python prefix with the --target flag: BASE=$(python3 -c 'import sys;print(sys.base_prefix)'); SITE=$(python3 -c 'import site;print(site.getsitepackages()[0])'); $BASE/bin/python3 -m pip install --target="$SITE" <pkg>
- Removed outdated information regarding pve.local llama.cpp and Abacus.ai API keys.

## Concepts
- virtual environment rotation
- pip --target
- Hermes venv
- ephemeral environments

## Files
- `memory`

_Importance: 5 · Confidence: 1_
