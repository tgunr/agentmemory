---
type: discovery
title: cua-driver installed with socket and PID files
description: Environment check for the computer-use driver on macOS
resource: agentmemory://observation/obs_mwjfyt0t_66ef3646a7db
tags: ["cua-driver", "computer-use automation", "Unix socket", "PID file", "macOS app bundle", "discovery"]
timestamp: 2026-11-16T15:52:00.309845+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 3
confidence: 1
---
# Summary

The agent probed the system to verify the cua-driver computer-use dependency was installed and running. It found the binary, an app bundle under the Hermes computer-use directory, and a live socket/PID pair in the Library cache, confirming the driver is set up for local automation use.

## Facts
- cua-driver binary is installed at /Users/davec/.local/bin/cua-driver
- ~/.hermes/computer-use exists and contains a CuaDriver.app bundle (directory, 96 bytes, dated Sep 15 16:52)
- No cua-related entry found under /Applications via grep -i cua
- Runtime cache directory is /Users/davec/Library/Caches/cua-driver
- Unix socket at /Users/davec/Library/Caches/cua-driver/cua-driver.sock and PID file at /Users/davec/Library/Caches/cua-driver/cua-driver.pid exist
- Command exit code 0

## Concepts
- cua-driver
- computer-use automation
- Unix socket
- PID file
- macOS app bundle

## Files
- `/Users/davec/.local/bin/cua-driver`
- `~/.hermes/computer-use/CuaDriver.app`
- `/Users/davec/Library/Caches/cua-driver/cua-driver.sock`
- `/Users/davec/Library/Caches/cua-driver/cua-driver.pid`

_Importance: 3 · Confidence: 1_
