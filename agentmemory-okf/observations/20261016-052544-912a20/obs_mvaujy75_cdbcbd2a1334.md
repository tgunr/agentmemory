---
type: CommandRun
title: Dump GUI-launched shell environment via osascript
description: Probed GUI-like environment and startup timing using osascript + zsh -ilc
resource: agentmemory://observation/obs_mvaujy75_cdbcbd2a1334
tags: ["macOS osascript", "zsh interactive login shell", "environment variables", "SSH tunnel", "Hermes runtime configuration", "GUI session environment", "commandrun"]
timestamp: 2026-10-16T10:50:43.547609+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 3
confidence: 1
---
# Summary

The agent ran an osascript-driven shell script to capture the environment visible to a GUI-like login zsh process into /tmp/kilox/gui-env.txt and inspected its first 30 lines. The result confirms macOS 27.0, XQuartz DISPLAY, an already-running SSH tunnel (PID 75074), and Hermes/terminal runtime settings; credential values were present and are redacted here. This profiling helps understand how the agent environment inherits GUI session variables and session configuration.

## Facts
- Command ran: osascript -e 'do shell script "cd /; /usr/bin/time -p /bin/zsh -ilc \"/usr/bin/env > /tmp/kilox/gui-env.txt\" 2>&1"' then tail -5 and head -30 of /tmp/kilox/gui-env.txt
- Timing: real 1.97, user 0.11, sys 0.05
- System: macOS ProductVersion 27.0, BuildVersion 26A428
- Network interfaces include 127.51.68.120, 10.1.2.7, and 192.168.88.7
- DISPLAY=/var/run/com.apple.launchd.UXkzMQsDxY/org.xquartz:0
- SSH tunnel already running with PID 75074 ("Warning: Tunnel is already running")
- Environment includes HERMES_HOME=/Users/davec/.hermes, HERMES_GATEWAY_SESSION=1, HERMES_SESSION_SOURCE=desktop, HERMES_UI_SESSION_ID=bcb28832, SHELL=/bin/zsh
- Environment includes AGENT_BROWSER_EXECUTABLE_PATH=/Applications/Google Chrome.app/Contents/MacOS/Google Chrome
- Other env vars: TERMINAL_CONTAINER_CPU=1, TERMINAL_PERSISTENT_SHELL=True, TERMINAL_LIFETIME_SECONDS=300, HERMES_MAX_ITERATIONS=100, HERMES_TURN_LEASE_TIMEOUT=5, BROWSER_INACTIVITY_TIMEOUT=120
- Environment contains credential variables (KILO_API_KEY, JIRA_API_KEY) whose values are omitted

## Concepts
- macOS osascript
- zsh interactive login shell
- environment variables
- SSH tunnel
- Hermes runtime configuration
- GUI session environment

## Files
- `/tmp/kilox/gui-env.txt`

_Importance: 3 · Confidence: 1_
