---
type: FileRead
title: service-debugging skill content
description: Debug local daemons with selective endpoint failures
resource: agentmemory://observation/obs_muuuxxql_01bfeea8991f
tags: ["daemon debugging", "launchd", "systemd", "native module ABI", "runtime verification", "endpoint isolation", "fileread"]
timestamp: 2026-10-05T06:17:17.321278+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 3
confidence: 1
---
# Summary

Read the service-debugging skill, which documents how to debug misbehaving local daemons. It emphasizes verifying the actually running process's runtime (often different from the shell's), rebuilding native modules against that runtime, and using a launchd-spawned probe script rather than trusting shell-based diagnostics.

## Facts
- Skill service-debugging v1.0.0 by Hermes Agent, MIT, platforms linux/macos; related skill systematic-debugging
- Covers long-running local services (Node/Python daemons under launchd/systemd) that are up but misbehaving (endpoint 500s, stale rebuild symptoms, ABI errors)
- Phase 1: verify the running daemon's actual runtime, which often differs from the interactive shell's runtime
- Commands: WPID=$(pgrep -f "dist/index.mjs"); NODEBIN via lsof; node -v and process.versions.modules; launchctl list
- Rebuild native modules against the worker's bin and confirm .node mtime moves; stderr names the running ABI
- Phase 1b: agent shell can lie about service runtime due to wrappers rewriting python -c and inherited env vars
- Re-measure by having launchd spawn diagnostic: bash scripts/launchd_ground_truth_probe.sh /tmp/probe.py /tmp/probe.json
- Write probe as a real script file, never python -c; copy service env vars into plist EnvironmentVariables; env -i is not equivalent to launchd

## Concepts
- daemon debugging
- launchd
- systemd
- native module ABI
- runtime verification
- endpoint isolation

## Files
- `~/Library/LaunchAgents/*.plist`
- `scripts/launchd_ground_truth_probe.sh`

_Importance: 3 · Confidence: 1_
