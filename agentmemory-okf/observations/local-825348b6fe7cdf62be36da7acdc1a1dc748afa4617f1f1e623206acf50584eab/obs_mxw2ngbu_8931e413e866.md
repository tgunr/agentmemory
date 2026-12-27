---
type: CommandRun
title: Launch Freefall.app and verify readiness
description: Relaunched Freefall after moving old build to trash, registered with LaunchServices, and checked process status
resource: agentmemory://observation/obs_mxw2ngbu_8931e413e866
tags: ["macOS app launch", "LaunchServices lsregister", "Freefall app readiness", "screen recording permission", "accessibility permission", "commandrun"]
timestamp: 2026-12-20T16:39:58.314793+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

The command relaunched Freefall.app after replacing the previous installation, unregistering the old app from LaunchServices and registering the new one. It launched with a sanitized environment and confirmed both the GUI app and the CLI server process were running. Readiness check shows microphone is allowed but accessibility and screen recording permissions are missing, which are flagged as problems.

## Facts
- Moved Freefall-previous-installed.app to ~/.Trash and unregistered it via lsregister
- Registered /Applications/Freefall.app with LaunchServices
- Launched Freefall with cleaned environment (PYTHONPATH, VIRTUAL_ENV, CONDA_PREFIX, KILO_API_KEY, OLLAMA_API_KEY unset)
- Process 12079: /Applications/Freefall.app/Contents/MacOS/Freefall running
- Process 12083: freefall.cli serve on 127.0.0.1:8765 with kilo:kilo-auto/efficient provider running
- readiness.json reports provider: Kilo, model_key: saved, microphone: allowed, problems: screen-recording and accessibility
- accessibility: false, screen_recording: false, screen_frames_seen: false
- Exit code 0, duration 10895ms

## Concepts
- macOS app launch
- LaunchServices lsregister
- Freefall app readiness
- screen recording permission
- accessibility permission

## Files
- `/Applications/Freefall.app`
- `/Users/davec/.Trash/Freefall-previous-installed.app`
- `app/build/Freefall.app`
- `$HOME/Library/Application Support/Freefall/readiness.json`

_Importance: 5 · Confidence: 1_
