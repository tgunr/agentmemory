---
type: file_edit
title: Add registry discrepancy pitfall to project-workspace-setup skill
description: PATCH to autonomous-ai-agents SKILL.md clarifying trust in side panel and session state
resource: agentmemory://observation/obs_mtbof2w9_98aeb7aba996
tags: ["project registry reconciliation", "multi-profile Hermes workspace setup", "agent skills documentation", "Desktop Projects sidebar", "gateway session cwd", "file_edit"]
timestamp: 2026-08-27T15:27:20.166630+00:00
source: agentmemory
session_id: 20260827_101104_eb3618
importance: 5
confidence: 1
---
# Summary

A skill documentation patch added a pitfall about trusting the Desktop Projects sidebar and live session state when the project registry disagrees. This reduces wasted re-prompting and helps recover the correct workspace path before registering the project for future sessions.

## Facts
- Edited /Users/davec/.hermes/skills/autonomous-ai-agents/project-workspace-setup/SKILL.md by adding a Pitfalls bullet about unreliable project registry data.
- The new bullet warns that projects.yaml and project_list can be stale or wrong: the Desktop Projects sidebar may show a project absent from projects.yaml and projects.db, and project_list may report a different active project than the side panel.
- When the user says they are in the leveler project but the registry shows something else, trust the side panel and session state, then inspect kanban logs, agent.log, or the live gateway session cwd to recover the real path before re-prompting.
- After recovering the path, register the project in projects.yaml/projects.db so future sessions resolve it automatically.
- Existing guidance retained: the registry is general, not CNC-only; non-CNC projects such as an iOS/Swift app belong in the active/default profile's projects.yaml, not profiles/cnc; check the active profile and register new projects there.
- Always write to ~/.hermes/profiles/<PROFILE>/workspace/ using the active profile, never hardcode cnc from another session.

## Concepts
- project registry reconciliation
- multi-profile Hermes workspace setup
- agent skills documentation
- Desktop Projects sidebar
- gateway session cwd

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/project-workspace-setup/SKILL.md`

_Importance: 5 · Confidence: 1_
