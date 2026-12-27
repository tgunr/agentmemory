---
type: CommandRun
title: Read Electron deep-link protocol source file
description: Viewing first 60 lines of deep-link-protocol.ts via terminal
resource: agentmemory://observation/obs_mxub3bsn_bcfb432ed9d2
tags: ["Electron deep links", "protocol registration", "handleLaunchDeepLink", "extractDeepLink", "commandrun"]
timestamp: 2026-12-19T11:00:43.511537+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

The agent inspected the first 60 lines of the Electron deep-link protocol module to understand how hermes:// URLs are registered and routed. The file reveals that handleLaunchDeepLink processes launch links by validating scheme and hostname before activating the window, while extractDeepLink pulls the first matching URL from argv. OS-level protocol registration can be disabled via the HERMES_DESKTOP_SKIP_PROTOCOL_REGISTRATION environment variable used by E2E harnesses.

## Facts
- Executed `sed -n '1,60p' apps/desktop/electron/deep-link-protocol.ts` in ~/.hermes/hermes-agent
- File defines ProtocolRegistrar interface with setAsDefaultProtocolClient method
- File defines DeepLinkProtocolOptions interface with app, protocol, env, defaultApp, argv, execPath, resolve, log fields
- handleLaunchDeepLink validates scheme and hostname 'launch', then activates the window and returns true
- extractDeepLink returns the first scheme:// URL in argv, or null if argv is not an array
- OS protocol registration (e.g., Windows HKCU\Software\Classes\<protocol>) can be skipped with HERMES_DESKTOP_SKIP_PROTOCOL_REGISTRATION=1
- Command completed successfully with exit code 0 in 106ms

## Concepts
- Electron deep links
- protocol registration
- handleLaunchDeepLink
- extractDeepLink

## Files
- `apps/desktop/electron/deep-link-protocol.ts`

_Importance: 3 · Confidence: 1_
