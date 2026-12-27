---
type: task
title: Kanban task t_68d87b6d: Scaffold PopClip extension bundle for Hermes action
description: Ready task, priority 0, scratch workspace, assignee default, two children
resource: agentmemory://observation/obs_mxub7s9o_9ff0eaddfdac
tags: ["PopClip extension", ".popclipext bundle", "Config.plist", "Hermes action", "Kanban task", "task"]
timestamp: 2026-12-19T11:04:11.484927+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

Retrieved Kanban task t_68d87b6d, a ready scaffolding task for a PopClip extension bundle exposing a Hermes action. The task specifies bundle structure, Config.plist metadata, three user settings, thin script entrypoint, and TODO stubs without implementing the network call. Two child tasks exist; no blockers.

## Facts
- Task id t_68d87b6d, title "Scaffold PopClip extension bundle and settings", status ready, assignee default, priority 0, workspace scratch (unresolved path)
- Requires a .popclipext bundle with Config.plist (name, identifier, description, icon, action title, requirements), a script entrypoint, and a README
- User-configurable settings: Hermes endpoint URL, auth token, and behavior when no selection exists (use clipboard / show error)
- Script should stay thin; reusable logic in a separate file if PopClip's interpreter supports it
- Acceptance: bundle validates/loads in PopClip on macOS, shows a Hermes action, reads config values, contains TODO stubs for send logic; do not implement network call unless trivial
- Created by auto-decomposer; has children t_025d5325 and t_910c8483; no parents or unsatisfied parents
- Recent worker history includes VoIP outbound caller ID changes, FreePBX inbound route fix, Ollama router enablement, and Docmost deployment

## Concepts
- PopClip extension
- .popclipext bundle
- Config.plist
- Hermes action
- Kanban task

_Importance: 5 · Confidence: 1_
