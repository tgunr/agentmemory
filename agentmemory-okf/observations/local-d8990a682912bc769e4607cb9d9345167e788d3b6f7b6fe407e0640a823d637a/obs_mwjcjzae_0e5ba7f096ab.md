---
type: discovery
title: Explore build scripts and environment setup
description: Inspecting hermes-agent build orchestration and package manager tools
resource: agentmemory://observation/obs_mwjcjzae_0e5ba7f096ab
tags: ["dependency orchestration", "python virtualenv", "dmgbuild", "pm tool", "lockfile management", "discovery"]
timestamp: 2026-11-16T14:16:29.788279+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 5
confidence: 1
---
# Summary

The agent explored the directory structure of the hermes-agent build system. It identified the existence of a 'pm' tool used for dependency management and examined the DMG build preparation script to understand how native macOS tools are provisioned.

## Facts
- Build scripts are located in ~/.hermes/hermes-agent/scripts/build/
- Python virtual environments available: .venv, venv, and pm
- A custom tool/module named 'pm' is used for tool preparation and path management
- prepare_dmgbuild.py uses 'pm' to manage 'dmgbuild' dependencies and versions via a lockfile
- The system requires native macOS for dmgbuild preparation

## Concepts
- dependency orchestration
- python virtualenv
- dmgbuild
- pm tool
- lockfile management

## Files
- `~/.hermes/hermes-agent/apps/desktop/scripts/prepare_dmgbuild.py`
- `~/.hermes/hermes-agent/scripts/build/`

_Importance: 5 · Confidence: 1_
