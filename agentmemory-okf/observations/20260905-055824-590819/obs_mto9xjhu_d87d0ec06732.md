---
type: Observation
title: Skill patches applied: macos-process-control and hermes-gateway-control
description: skill_manage tool applied 2 patch operations successfully
resource: agentmemory://observation/obs_mto9xjhu_d87d0ec06732
tags: ["launchd wrapper directory creation", "Ollama service management", "process control", "skill patching", "observation"]
timestamp: 2026-09-05T11:02:47.534796+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 5
confidence: 1
---
# Summary

The skill_manage tool applied two patches to existing skills. The macos-process-control skill was expanded with launchd wrapper pitfalls and Ollama service management rules. The hermes-gateway-control skill was expanded with protected service identities and a /tmp-only scratch path policy.

## Facts
- Patched skill "macos-process-control" to add pitfall about optional-volume assumptions in launchd wrappers
- Added rule: create target directory tree and log file parent directories before exec ollama serve line
- Added rule: avoid multiple Ollama launchd jobs for same binary to prevent RAM waste and shutdown complications
- Patched skill "hermes-gateway-control" to add known service identities to preserve: net.polymicro.ollama and com.ollama.ollama
- Added scratch/temp path policy: write verification and temp scripts under /tmp only, not /var/folders
- Both patch operations returned success with null file_path values

## Concepts
- launchd wrapper directory creation
- Ollama service management
- process control
- skill patching

_Importance: 5 · Confidence: 1_
