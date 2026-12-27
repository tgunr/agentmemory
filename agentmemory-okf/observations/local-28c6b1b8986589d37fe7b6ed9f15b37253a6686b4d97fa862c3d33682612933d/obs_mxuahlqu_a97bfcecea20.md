---
type: Search
title: Electron deep-link / single-instance launch architecture grep
description: Explored how hermes:// deep links and blueprint commands flow through macOS open-url and Win/Linux second-instance argv, and how the single-instance lock gates relaunch.
resource: agentmemory://observation/obs_mxuahlqu_a97bfcecea20
tags: ["Electron deep links (hermes:// protocol)", "requestSingleInstanceLock / second-instance", "macOS open-url event", "blueprint command routing", "desktop integrations React hook", "app exit on lock failure", "search"]
timestamp: 2026-12-19T10:43:49.974425+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

A read-only grep of the desktop Electron app was run to locate deep-link and single-instance launch handling. The results map the hermes:// blueprint protocol across the main process, the singleton lock, and the renderer desktop-integrations hook, which should guide any change to relaunch or blueprint routing.

## Facts
- electron/main.ts (lines ~16631-16823) contains the deep-link and single-instance wiring: hermes://blueprint/<key>?slot=val parses to host "blueprint" and path "/<key>", with three delivery paths — macOS 'open-url', Win/Linux running-app 'second-instance' (argv), and Win/Linux cold-start argv.
- electron/dock-launch-order.ts documents that when requestSingleInstanceLock() fails, app.exit(0) runs, so a second hermes:// launch arrives as 'second-instance' argv instead.
- electron/bundle-launch-handoff.ts (~line 199-246) defines a LockApp/App type using requestSingleInstanceLock, getPath, getVersion, isPackaged, and exit; notes the lock can be lost after 'ready' sends the holder 'second-instance' whose handler activates its window.
- electron/singleton-lock.ts (line 62) concerns a probe seeing a defunct owner as alive, which blocks requestSingleInstanceLock().
- electron/linux-sandbox-relaunch.ts (line 38) notes a long TMPDIR would hang requestSingleInstanceLock().
- electron/main-window-lifecycle.ts line 55 is the primary instance's 'second-instance' handler (line 78 logs "[second-instance] relaunch (deepLink=yes|no)"); line 121 relates foreground focus per issue #83998 for second-instance / dock-activate / tray-click.
- electron/fixtures/nvidia-recovery.ts line 25 uses app.requestSingleInstanceLock() as a primary-instance guard.
- src/app/contrib/hooks/use-desktop-integrations.ts line 470 maps blueprint/<name>?... to a reviewable /blueprint command in the composer.
- The grep excluded *.test.* files and returned exit_code 0.

## Concepts
- Electron deep links (hermes:// protocol)
- requestSingleInstanceLock / second-instance
- macOS open-url event
- blueprint command routing
- desktop integrations React hook
- app exit on lock failure

## Files
- `electron/main.ts`
- `electron/dock-launch-order.ts`
- `electron/deep-link-protocol.ts`
- `electron/bundle-launch-handoff.ts`
- `electron/singleton-lock.ts`
- `electron/linux-sandbox-relaunch.ts`
- `electron/fixtures/nvidia-recovery.ts`
- `electron/main-window-lifecycle.ts`
- `src/app/contrib/hooks/use-desktop-integrations.ts`

_Importance: 3 · Confidence: 1_
