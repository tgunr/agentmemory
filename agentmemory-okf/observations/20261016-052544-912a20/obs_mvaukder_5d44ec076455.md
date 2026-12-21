---
type: FileRead
title: Read setup_tunnel.sh tunnel lifecycle and SSH forwarding logic
description: Lines 60-140 of /Users/davec/.boomerang/setup_tunnel.sh
resource: agentmemory://observation/obs_mvaukder_5d44ec076455
tags: ["SSH remote port forwarding", "bash script lifecycle management", "PID file stale process detection", "config parsing with grep and sed", "fileread"]
timestamp: 2026-10-16T10:51:03.263185+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 2
confidence: 1
---
# Summary

The agent continued reading setup_tunnel.sh to understand how an SSH reverse tunnel is managed. The script handles config parsing, PID-based process checks, tunnel start and verification, and status reporting, which matters for reliable long-running tunnel deployment.

## Facts
- Config parsing uses grep -o plus sed to extract local_port (default 22222), remote_host, and remote_user from $CONFIG_FILE
- is_tunnel_running checks $TUNNEL_PID_FILE with kill -0 and deletes stale PID files when the process is gone
- kill_tunnel sends kill to the PID, sleeps 2 seconds, then removes the PID file
- setup_tunnel accepts remote_host, remote_user, local_port, and optional remote_port (default 22223) and runs ssh -N -R with ExitOnForwardFailure=yes, ServerAliveInterval=30, ServerAliveCountMax=3, forwarding remote_port to localhost:local_port
- Tunnel PID is written to $TUNNEL_PID_FILE, script sleeps 3 seconds, verifies with kill -0, and calls error_exit if the tunnel fails to start
- Missing SSH key at $SSH_KEY triggers a warning that passwordless authentication must be configured
- show_status prints success with PID if running, otherwise a red SSH tunnel is not running message
- main creates the log directory, loads config, and dispatches on first arg defaulting to status; start warns and exits 0 if a tunnel is already running, otherwise parses remote host/user from args 2 and 3

## Concepts
- SSH remote port forwarding
- bash script lifecycle management
- PID file stale process detection
- config parsing with grep and sed

## Files
- `/Users/davec/.boomerang/setup_tunnel.sh`

_Importance: 2 · Confidence: 1_
