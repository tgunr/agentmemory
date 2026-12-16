---
type: discovery
title: Inspect bootstrap and run scripts
description: Exploring OpenWarp project setup and execution entry points
resource: agentmemory://observation/obs_mxoofss0_a9e0efe22f31
tags: ["bash bootstrap script", "development environment setup", "platform-specific installation", "agent skills management", "discovery"]
timestamp: 2026-12-15T12:27:43.344097+00:00
source: agentmemory
session_id: local-ace358094bb9d15b629589b369ccdc8f914f6d692b44d114089f490b1c6891ff
importance: 4
confidence: 1
---
# Summary

I examined the contents of `script/bootstrap` and `script/run` within the OpenWarp repository to understand how the development environment is initialized and how the application is executed. This provides insight into the required dependencies and the build/run workflow.

## Facts
- The project uses `script/bootstrap` to prepare development environments.
- `script/bootstrap` supports macOS and Linux platform-specific installation steps.
- Bootstrap manages common agent skills via `skills-lock.json`.
- Environment variables like `WARP_SKIP_SUDO_PROMPT` and `WARP_SKIP_COMMON_SKILLS_INSTALL` control automation behavior.
- Bootstrap handles dependencies including Cargo, Homebrew, PowerShell, Docker, and gcloud.

## Concepts
- bash bootstrap script
- development environment setup
- platform-specific installation
- agent skills management

## Files
- `~/Work/OpenWarp/script/bootstrap`
- `~/Work/OpenWarp/script/run`

_Importance: 4 · Confidence: 1_
