---
type: CommandRun
title: Verify desktop app build status
description: Checking build logs and line count for hermes-desktop build
resource: agentmemory://observation/obs_mxnm25si_1c85abc4a6cb
tags: ["macOS desktop build", "ad-hoc signing", "gateway restart", "mixed sys.modules", "commandrun"]
timestamp: 2026-12-14T18:33:21.618933+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 4
confidence: 1
---
# Summary

Executed a command to sleep, tail the build log, and count lines to verify the desktop app build process. The build completed successfully using ad-hoc signing, though a warning regarding gateway restarts was noted.

## Facts
- The desktop packaged app build was successful (EXIT=0).
- Build output location: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Warning issued: Previous `hermes update` did not restart gateways, potentially causing mixed sys.modules.
- No Developer ID was configured, so ad-hoc signing was used via CSC_IDENTITY_AUTO_DISCOVERY=false.
- Log file located at /tmp/hermes-desktop-build.log

## Concepts
- macOS desktop build
- ad-hoc signing
- gateway restart
- mixed sys.modules

## Files
- `/tmp/hermes-desktop-build.log`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 4 · Confidence: 1_
