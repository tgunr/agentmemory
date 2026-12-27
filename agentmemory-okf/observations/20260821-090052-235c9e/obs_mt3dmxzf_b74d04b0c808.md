---
type: FileRead
title: Read electron-main.mjs backend environment and health helpers
description: Lines 1195-1235 of the bundled Electron main process
resource: agentmemory://observation/obs_mt3dmxzf_b74d04b0c808
tags: ["Electron backend spawn", "Python environment configuration", "PEP 540 UTF-8 mode", "backend health probe", "fileread"]
timestamp: 2026-08-21T20:03:21.861562+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

This section of the bundled Electron main process configures the spawned Python backend environment, including merged Python path entries, forced UTF-8 mode, and desktop backend PATH construction. It also defines backend readiness/health probe timing constants and remote session-expired error classification helpers.

## Facts
- Builds backend environment with PYTHONPATH from appendUniquePathEntries([...pythonPathEntries, currentPythonPath], { delimiter }).
- Sets PYTHONUTF8 to currentEnv?.PYTHONUTF8 ?? "1" to force PEP 540 UTF-8 mode for the spawned Python backend.
- Builds the backend PATH via buildDesktopBackendPath({ hermesHome, venvRoot, currentPath: currentPathValue(currentEnv, platform), platform, pathModule }).
- Defines backend health constants: DEFAULT_BACKEND_READY_TIMEOUT_MS=45000, DEFAULT_BACKEND_READY_POLL_MS=500, DEFAULT_HEALTH_PROBE_TIMEOUT_MS=5000.
- Defines REMOTE_SESSION_EXPIRED_MESSAGE and helpers isMissingHealthEndpointError, isAuthRejectionError, isGatedMissingHealthError, and makeReauthRequiredError.

## Concepts
- Electron backend spawn
- Python environment configuration
- PEP 540 UTF-8 mode
- backend health probe

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 2 · Confidence: 1_
