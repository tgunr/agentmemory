---
type: CommandRun
title: Inspect git diff for Hermes desktop i18n and status bar changes
description: Reviewing uncommitted changes in the Hermes agent repository
resource: agentmemory://observation/obs_munyvfqa_c92e0bd35880
tags: ["i18n translation keys", "TypeScript type definitions", "status bar items", "desktop app UI", "package.json changes", "commandrun"]
timestamp: 2026-09-30T10:32:55.902852+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 5
confidence: 1
---
# Summary

A terminal command reviewed uncommitted diffs in the Hermes agent repo, focusing on desktop i18n and status-bar UI changes. The changes introduce project-switcher translation keys and a settings menu item while updating the status bar hook and translation types. This matters for verifying the scope of local edits before commit or review.

## Facts
- The command ran `git diff --stat` plus a targeted diff of `apps/desktop/src/i18n/en.ts` in `~/.hermes/hermes-agent` and exited 0.
- `git diff --stat` reports 4 files changed: 30 insertions and 8 deletions across `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`, `apps/desktop/src/i18n/en.ts`, `apps/desktop/src/i18n/types.ts`, and `package.json`.
- `apps/desktop/src/i18n/en.ts` gains a `projectSwitcher` translation block with `title: 'Project'`, `allProjects: 'All projects'`, and `newProject: 'New project…'`, plus a settings-menu entry `toggleProject: 'Project'`.
- The same i18n diff reformats the `status` object for unread, needsInput, and working counts relative to `remoteOverride`; the `remoteOverride` entries for `menuItem`, `badge`, and `title` remain present.
- `use-statusbar-items.tsx` has 11 added lines, `types.ts` has 1 added line, and `package.json` has 3 changed lines.

## Concepts
- i18n translation keys
- TypeScript type definitions
- status bar items
- desktop app UI
- package.json changes

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `package.json`

_Importance: 5 · Confidence: 1_
