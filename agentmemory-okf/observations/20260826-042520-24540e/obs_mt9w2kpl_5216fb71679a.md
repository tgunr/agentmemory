---
type: FileRead
title: Read projects.yaml project registry
description: Profiles index mapping AI projects to paths and session histories
resource: agentmemory://observation/obs_mt9w2kpl_5216fb71679a
tags: ["project registry YAML", "Hermes profiles", "AgentMemory", "EXO distributed inference", "ComfyUI", "profile propagation bug", "fileread"]
timestamp: 2026-08-26T09:26:01.300972+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 4
confidence: 1
---
# Summary

The file was read to recover the project registry that maps AI workspaces to their paths, tags, and linked sessions. It documents four active projects and a known Hermes desktop profile-propagation bug that affects which profile Desktop GUI sessions use.

## Facts
- Registry file: /Users/davec/.hermes/profiles/ai/projects.yaml, YAML format with projects list.
- AgentMemory entry: description covers session observation storage, /session/start sync, env fallback chain, SSE inbox; category ai, status active, path /Volumes/AI/agentmemory.
- Hermes entry: description covers Hermes Agent source tree, skills, profiles, gateway; ~/.hermes is the project root and hermes-agent checkout at /Volumes/AI/hermes-agent is symlinked into ~/.hermes; path /Users/davec/.hermes.
- Hermes note (2026-07-04 13:24 UTC): 'hermes -p ai desktop' does not propagate profile to backend serve; PID 2848 launched with '-p ai' but spawned serve PID 11815 lacks HERMES_PROFILE and --profile, defaulting to 'default'; Desktop GUI sessions always use default profile; workaround is 'ai chat' (TUI) or 'ai dashboard'.
- EXO entry: distributed inference cluster setup/deployment/nodes/model sharding; category ai, tags exo, cluster, distributed-inference, status active, path /Volumes/AI/exo; one session 20260701_040209_4ee2de for install on Mac and Proxmox.
- Comfy entry: ComfyUI workflows, image generation, local Stable Diffusion pipeline; category ai, tags comfyui, image-generation, stable-diffusion, status active, path /Volumes/AI/Comfy.
- Hermes sessions recorded include remote gateway access, profile 'personal' project creation fix, two default profiles investigation, moving Hermes data to Samba share, localhost password config, Windows gateway connection, AgentMemory service startup/verify, authentication tests, Hermes vs Odysseus and OpenHuman vs Hermes comparisons, and workspace file inventory.

## Concepts
- project registry YAML
- Hermes profiles
- AgentMemory
- EXO distributed inference
- ComfyUI
- profile propagation bug

## Files
- `/Users/davec/.hermes/profiles/ai/projects.yaml`

_Importance: 4 · Confidence: 1_
