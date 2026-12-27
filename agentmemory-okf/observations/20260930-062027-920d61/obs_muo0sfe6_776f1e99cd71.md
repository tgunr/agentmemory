---
type: CommandRun
title: Launching packaged Hermes Desktop verification run
description: Executed hermes desktop with --skip-build and a 180-second timeout to verify packaged app launch
resource: agentmemory://observation/obs_muo0sfe6_776f1e99cd71
tags: ["Hermes Desktop Electron app", "macOS packaged app launch verification", "sandbox extension permission failure", "NODE_OPTIONS unsupported in packaged apps", "GPU process crash exit_code 15", "timeout exit 124", "commandrun"]
timestamp: 2026-09-30T11:26:34.730733+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

The agent launched the packaged Hermes Desktop app to verify the release build, skipping the package build to save time. Launch triggered sandbox permission failures and Electron/GPU issues, and the process did not exit cleanly within the 180-second timeout. This matters for diagnosing whether the packaged macOS app starts reliably or needs a fix.

## Facts
- Command used: cd ~ && timeout 180 hermes desktop --skip-build 2>&1 | tee /tmp/hermes-verify-launch.log | tail -80, capturing exit via PIPESTATUS
- Build was skipped; executable used was /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- App launched as /Applications/Hermes.app/Contents/MacOS/Hermes
- Error: sandbox_extension_issue_file_to_process failed for /Applications/Hermes.app with code 1 (Operation not permitted)
- Electron reported that most NODE_OPTIONs are not supported in packaged apps
- Install stamp reported as f591ff4500c3 (main) [DIRTY] from local
- GPU process exited unexpectedly with exit_code=15 and the network service crashed and restarted
- Run ended with EXIT=124, indicating the 180-second timeout terminated the process

## Concepts
- Hermes Desktop Electron app
- macOS packaged app launch verification
- sandbox extension permission failure
- NODE_OPTIONS unsupported in packaged apps
- GPU process crash exit_code 15
- timeout exit 124

## Files
- `/tmp/hermes-verify-launch.log`
- `/Applications/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 5 · Confidence: 1_
