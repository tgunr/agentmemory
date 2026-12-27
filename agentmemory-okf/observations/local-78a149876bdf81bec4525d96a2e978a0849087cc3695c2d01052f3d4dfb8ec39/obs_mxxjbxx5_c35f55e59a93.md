---
type: file_write
title: Wrote Warp shell workaround to .zshrc.local
description: Created /Users/davec/.zshrc.local with zsh state fixes and Freefall signing config
resource: agentmemory://observation/obs_mxxjbxx5_c35f55e59a93
tags: ["zsh configuration", "shell initialization workaround", "Warp terminal", "Developer ID signing", "FREEFALL_SIGN_ID", "file_write"]
timestamp: 2026-12-21T17:14:40.889363+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Wrote /Users/davec/.zshrc.local as a post-.zshrc workaround for Warp's shell initialization quote escaping bug. The file cleans up partially initialized Warp variables, preserves WARP_BOOTSTRAPPED, configures zsh options for Warp subshells, and exports FREEFALL_SIGN_ID so Freefall local builds use a consistent Developer ID signature.

## Facts
- Tool: write_file, path: /Users/davec/.zshrc.local, bytes_written: 1447, status: ok
- File unset _hostname/_user/_msg, re-exports WARP_BOOTSTRAPPED, handles WARP_IS_SUBSHELL zsh options
- Exports FREEFALL_SIGN_ID="Developer ID Application: David Carlton (BG856GB4D8)" for local build signing
- Verified: true, lint skipped (no linter for .local files), dirs_created: true
- Workaround addresses Warp shell initialization quote escaping bug; sources after .zshrc

## Concepts
- zsh configuration
- shell initialization workaround
- Warp terminal
- Developer ID signing
- FREEFALL_SIGN_ID

## Files
- `/Users/davec/.zshrc.local`

_Importance: 5 · Confidence: 1_
