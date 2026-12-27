---
type: CommandRun
title: Inspect desktop app Node and npm build scripts
description: Remote command on pro.local in ~/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mvuldjww_59dd46cac9cd
tags: ["Node.js", "npm scripts", "desktop app build", "electron-builder", "packaging", "commandrun"]
timestamp: 2026-10-30T06:29:12.076479+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

The command checked the remote desktop app's Node version and npm scripts before a build or pack workflow. It confirmed a Node 26 environment and a build-to-pack chain, but did not show vite, tsc, or electron-builder binaries in node_modules/.bin.

## Facts
- Ran a remote terminal command on pro.local in ~/.hermes/hermes-agent/apps/desktop.
- Node.js version reported is v26.9.0.
- package.json build script is node scripts/build.mjs.
- package.json pack script runs the build and then invokes builder with --dir and --publish never.
- The check for vite, tsc, and electron-builder in node_modules/.bin returned no matching entries.
- The command exited with code 0 and no error output.

## Concepts
- Node.js
- npm scripts
- desktop app build
- electron-builder
- packaging

## Files
- `~/.hermes/hermes-agent/apps/desktop/package.json`

_Importance: 4 · Confidence: 1_
