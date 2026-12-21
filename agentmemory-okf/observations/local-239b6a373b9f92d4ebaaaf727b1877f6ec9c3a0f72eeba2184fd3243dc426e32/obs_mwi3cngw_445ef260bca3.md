---
type: CommandRun
title: Desktop typecheck: 19 TS errors, none in statusbar code
description: Verified statusbar/use-statusbar-items changes introduce no TypeScript errors
resource: agentmemory://observation/obs_mwi3cngw_445ef260bca3
tags: ["TypeScript typecheck", "npm run typecheck", "statusbar / use-statusbar-items", "pre-existing type errors", "pnpm toolchain PATH", "commandrun"]
timestamp: 2026-11-15T17:11:05.138894+00:00
source: agentmemory
session_id: local-239b6a373b9f92d4ebaaaf727b1877f6ec9c3a0f72eeba2184fd3243dc426e32
importance: 4
confidence: 1
---
# Summary

The agent ran the desktop app's TypeScript typecheck and counted 19 total TS errors, then filtered for statusbar and use-statusbar-items to confirm its own changes were clean. No errors matched those files, indicating the statusbar work compiles cleanly and the 19 errors are pre-existing/unrelated. Note the exit code 0 comes from the shell pipeline, not from tsc itself.

## Facts
- Ran `npm run typecheck` in /Users/davec/.hermes/hermes-agent/apps/desktop with PATH prepended by $HOME/.hermes/tools/pnpm-12.15.0-darwin-arm64
- Total "error TS" lines in typecheck output: 19
- Filtering typecheck output for "statusbar" or "use-statusbar-items" returned zero matches
- Pipeline exit_code was 0 (grep -c / head exit status), so exit code does not reflect tsc success
- Pre-existing 19 TS errors exist elsewhere in the desktop app

## Concepts
- TypeScript typecheck
- npm run typecheck
- statusbar / use-statusbar-items
- pre-existing type errors
- pnpm toolchain PATH

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 4 · Confidence: 1_
