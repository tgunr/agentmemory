---
type: discovery
title: Explore TUI project structure and moveSessionInto usage
description: Inspecting package.json and codebase references for session management
resource: agentmemory://observation/obs_mvwp020e_c69fa398a2ef
tags: ["Ink React components", "Nanostores state management", "slash commands", "session management", "discovery"]
timestamp: 2026-10-31T17:46:13.162801+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

The agent inspected the TUI package configuration and located the implementation and usage of `moveSessionInto`. This function appears central to a new feature involving project switching/management within the terminal UI.

## Facts
- Project name is hermes-tui, utilizing Ink and Nanostores for state management.
- The function `moveSessionInto` is defined in `ui-tui/src/domain/projects.ts`.
- `moveSessionInto` is used in `src/app/slash/commands/projects.ts` and `src/components/projectsPicker.tsx`.
- Git status shows several new/modified files related to a new projects-based slash command functionality.

## Concepts
- Ink React components
- Nanostores state management
- slash commands
- session management

## Files
- `~/.hermes/hermes-agent/ui-tui/package.json`
- `~/.hermes/hermes-agent/ui-tui/src/domain/projects.ts`
- `~/.hermes/hermes-agent/ui-tui/src/app/slash/commands/projects.ts`
- `~/.hermes/hermes-agent/ui-tui/src/components/projectsPicker.tsx`

_Importance: 5 · Confidence: 1_
