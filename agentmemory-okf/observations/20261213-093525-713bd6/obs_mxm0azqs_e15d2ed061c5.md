---
type: CommandRun
title: Inspect Hermes agent repo status, worktrees, and desktop app builds
description: Diagnostic git and app-state check in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxm0azqs_e15d2ed061c5
tags: ["git worktree", "git stash", "working tree status", "Electron desktop app build", "dmg packaging", "CFBundleShortVersionString", "hermes-agent", "commandrun"]
timestamp: 2026-12-13T15:36:35.956792+00:00
source: agentmemory
session_id: 20261213_093525_713bd6
importance: 3
confidence: 1
---
# Summary

Ran a diagnostic terminal command to capture the current state of the Hermes agent repository and installed desktop app. The checkout is clean on main with one autostash and an extra detached worktree for "foil-mailman". Desktop build artifacts are versioned 0.0.0, which may indicate unversioned or default-version builds.

## Facts
- Working tree is clean and on main tracking origin/main (no divergence indicated).
- Two worktrees: main checkout at /Users/davec/.hermes/.git/modules/hermes-agent (97b7187a78 [main]) and /Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman (8630981230, detached HEAD).
- One stash exists: stash@{0} "On main: hermes-update-autostash-20261123-124243".
- Two installed app bundles: /Applications/Hermes 2.app and /Applications/Hermes.app; CFBundleShortVersionString reports 0.0.0.
- Desktop release dir ~/.hermes/hermes-agent/apps/desktop/release contains Hermes-0.0.0-mac-arm64.dmg (157,456,996 bytes), .zip (151,320,894 bytes), blockmaps, and builder-debug.yml / builder-effective-config.yaml, dated Nov 16–Dec 10.

## Concepts
- git worktree
- git stash
- working tree status
- Electron desktop app build
- dmg packaging
- CFBundleShortVersionString
- hermes-agent

## Files
- `~/.hermes/hermes-agent`
- `~/.hermes/hermes-agent/.kilo/worktrees/foil-mailman`
- `/Applications/Hermes.app/Contents/Info.plist`
- `~/.hermes/hermes-agent/apps/desktop/release`
- `~/.hermes/hermes-agent/apps/desktop/release/Hermes-0.0.0-mac-arm64.dmg`
- `~/.hermes/hermes-agent/apps/desktop/release/builder-effective-config.yaml`

_Importance: 3 · Confidence: 1_
