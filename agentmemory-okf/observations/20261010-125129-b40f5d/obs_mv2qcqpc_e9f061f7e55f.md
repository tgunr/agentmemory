---
type: CommandRun
title: Inspect statusbar refactor diff and local Hermes bundle
description: Terminal command in hermes-agent repo
resource: agentmemory://observation/obs_mv2qcqpc_e9f061f7e55f
tags: ["React statusbar refactor", "SessionContextRail", "desktop app bundle", "commandrun"]
timestamp: 2026-10-10T18:30:59.373128+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

The command inspected the current statusbar implementation and local build artifacts. It confirms an in-progress or completed refactor consolidating gateway, profile, and project switchers into a single SessionContextRail, while the running app uses the locally built bundle.

## Facts
- Git diff of apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx shows import added for SessionContextRail from '@/app/shell/session-context-rail'.
- The diff removed the $profileRailVisible import and its usage in statusbar item dependencies.
- The statusbar now renders SessionContextRail instead of the compact ProfileSwitcher.
- The change replaces three separate compact switchers with one labeled session context group covering gateway, profile, and project.
- Local built bundle markers found: index-C4VYjzSi.js and session-CzIeKR3w.js.
- Hermes helper processes are running; /Applications/Hermes.app is not present.

## Concepts
- React statusbar refactor
- SessionContextRail
- desktop app bundle

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
