---
type: CommandRun
title: hermes desktop --help output
description: Terminal command showing Hermes desktop launcher options
resource: agentmemory://observation/obs_mxm9pc3k_80d3b3d9ba61
tags: ["Hermes CLI", "Electron desktop app launch options", "command help output", "commandrun"]
timestamp: 2026-12-13T19:59:41.696148+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 2
confidence: 1
---
# Summary

Ran `hermes desktop --help` to view available launcher options for the Hermes Electron desktop app. The output documents flags controlling build behavior, runtime selection, platform-specific setup (macOS TCC identity, Linux AppArmor), and UI features such as local models.

## Facts
- Command: hermes desktop --help 2&>1 | head -40
- Exit code: 0, duration: 1297ms
- Default behavior installs workspace Node deps, builds current OS's unpacked Electron app, then launches packaged artifact
- Key options: --source, --build-only, --fake-boot, --ignore-existing, --hermes-root, --cwd, --skip-build, --local, --force-build, --setup-tcc-identity, --identity, --install-apparmor-profile, --close-preview
- --setup-tcc-identity is macOS-only for self-signed code-signing certificate and TCC grants
- --install-apparmor-profile is Linux-only for Chromium user-namespace sandbox AppArmor profile
- Referenced paths: apps/desktop/dist, apps/desktop/release, ~/.hermes/hermes-agent

## Concepts
- Hermes CLI
- Electron desktop app launch options
- command help output

## Files
- `apps/desktop/dist`
- `apps/desktop/release`
- `~/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_
