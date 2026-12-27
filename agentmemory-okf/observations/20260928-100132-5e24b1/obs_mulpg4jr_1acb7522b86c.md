---
type: discovery
title: List software-development skills via skills_list
description: skills_list returned 17 skills in the software-development category
resource: agentmemory://observation/obs_mulpg4jr_1acb7522b86c
tags: ["skill registry", "software-development capabilities", "skills_list", "discovery"]
timestamp: 2026-09-28T20:33:32.676132+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked with the software-development category filter and returned 17 skill definitions. Each skill includes a name, description, and category, covering domains such as git automation, DXF/CAD processing, Hermes desktop development, V compiler builds, and Xcode agent integration. This establishes the available capability inventory for the software-development domain.

## Facts
- Tool: skills_list with category filter "software-development"
- 17 skills returned including cad-pattern-classifier, dxf-vector-files, git-auto-commit-watcher, git-recovery, git-workflows, github
- Additional skills: hermes-desktop, hermes-ui, okf-agentmemory-index, openscad-cad, openscad-printable, plan
- Additional skills: service-debugging, software-methodology, systematic-debugging, v-compiler-build, xcode-agents
- git-auto-commit-watcher runs as launchd agent, debounces commits per repo, uses hermes --cli -z for AI messages
- hermes-desktop covers Electron app build/repack/debug, asar repack ship path, WebSocket gateway-probe
- v-compiler-build covers V language compiler build on macOS SMB/NFS mounts with gmake bootstrap fix
- xcode-agents covers connecting AI agents to Xcode 27 via ACP or xcrun mcpbridge

## Concepts
- skill registry
- software-development capabilities
- skills_list

## Files
- `.hermes/plans/`

_Importance: 2 · Confidence: 1_
