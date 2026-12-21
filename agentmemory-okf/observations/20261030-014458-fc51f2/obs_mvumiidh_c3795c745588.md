---
type: discovery
title: skills_list returns available skill registry (truncated)
description: Enumerated installed skills, names plus descriptions and categories
resource: agentmemory://observation/obs_mvumiidh_c3795c745588
tags: ["skills registry", "skill discovery", "capability listing", "computer use automation", "macOS desktop control", "parked mode / scaffolding-only turns", "MCP config troubleshooting", "creative generation tools", "discovery"]
timestamp: 2026-10-30T07:01:02.973196+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 3
confidence: 1
---
# Summary

A routine skills_list call enumerated the agent's installed skill catalog, covering desktop automation, macOS networking, agent behavior/parking rules, config troubleshooting, and creative/generation tooling. The response was truncated, so only the first portion of the registry is captured, but it documents which capabilities exist and when each should be loaded.

## Facts
- skills_list returned success=true with a list of skills; each entry has name, description, and category (many with category=null).
- Output was truncated mid-entry at "touchdesigner", so the full skill count is unknown.
- Uncategorized/root skills include: computer-use, diy, macos-tcp-tuning-10gbe, name-assistant, polymicro-network (mini/pro/pve/mikrotik 10GbE topology), project-name-master, terminal-tool-selection, yuanbao (元宝 groups).
- Category agent-behavior/behavioral: parked-mode, session-discipline, parked-session-behavior — stay parked on scaffolding-only turns with no real instruction.
- Category apple: apple-reminders (via remindctl), macos-computer-use (background desktop control without stealing cursor/focus/Space).
- Category autonomous-ai-agents: merge-reconciler (neutral third-party resolution of agent merge conflicts).
- Category config/configuration: opencode-config (McpLocalConfig schema rules, env-vs-environment, command-array, type-required pitfalls, stale-cached-error restart trap), hermes-ssh-terminal (TERMINAL_SSH_* env vars and bashrc fixes).
- Category creative: ascii-art, baoyu-comic (知识漫画), comfyui, excalidraw, ideation, pixel-art, pretext, sketch, touchdesigner.
- computer-use skill is cross-platform (macOS, Windows, Linux) and should be loaded whenever the computer_use tool is available.
- terminal-tool-selection guidance: execute shell via Desktop Commander; read_terminal is view-only.

## Concepts
- skills registry
- skill discovery
- capability listing
- computer use automation
- macOS desktop control
- parked mode / scaffolding-only turns
- MCP config troubleshooting
- creative generation tools
- 知识漫画
- 元宝 groepen

_Importance: 3 · Confidence: 1_
