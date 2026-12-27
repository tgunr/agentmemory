---
type: CommandRun
title: Committed desktop statusbar profile-scoping fix
description: Terminal git commit on branch projects/nesting
resource: agentmemory://observation/obs_mxiwd6ly_9a2f7ae0c687
tags: ["git commit", "desktop app", "statusbar profile filtering", "commandrun"]
timestamp: 2026-12-11T11:23:01.174041+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to stage, commit, and verify a change in the Hermes desktop app. The commit scopes the statusbar projects popup to the active gateway profile in all-profiles mode, keeping profile-less rows that belong to the gateway's own home, and applies the filter to both menu rows and the hidden check. Lint passed and the commit succeeded cleanly.

## Facts
- Commit hash: 68abcffdff
- Branch: projects/nesting (HEAD)
- 1 file changed, 10 insertions(+), 2 deletions(-)
- Commit message: fix(desktop): scope statusbar projects popup to the active profile
- Exit code: 0, no errors

## Concepts
- git commit
- desktop app
- statusbar profile filtering

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
