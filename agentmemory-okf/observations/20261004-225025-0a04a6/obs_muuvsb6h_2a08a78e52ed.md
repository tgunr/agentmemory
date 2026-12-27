---
type: FileRead
title: Viewed service-debugging skill document
description: Debugging long-running local daemons with selective endpoint failures
resource: agentmemory://observation/obs_muuvsb6h_2a08a78e52ed
tags: ["daemon debugging", "launchd", "systemd", "runtime mismatch", "native module ABI", "endpoint isolation", "fileread"]
timestamp: 2026-10-05T06:40:54.421991+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Retrieved the full service-debugging skill, which guides debugging long-running local daemons that are "up" but misbehaving. It emphasizes verifying the running process's actual runtime rather than the shell's, rebuilding native modules against the worker's interpreter, and using launchd-spawned probes (not shell env) to ground-truth a service's Python environment.

## Facts
- Skill "service-debugging" v1.0.0 by Hermes Agent, platforms linux/macos, related to systematic-debugging
- Targets long-running local services (Node/Python daemons under launchd/systemd) that are up but misbehaving
- Phase 1: verify the RUNNING process's actual runtime, not the shell's; daemons often run under a different node/python than interactive shell
- Rebuild native modules against the worker's bin; confirm binary mtime moves and require succeeds under worker's node
- Phase 1b: agent's own shell can lie about service runtime; wrappers rewrite python -c through runpy/exec, inherited env vars can repoint sys.executable
- Re-measure by having launchd spawn diagnostic via scripts/launchd_ground_truth_probe.sh /tmp/probe.py /tmp/probe.json
- Write probe as real script file, never python -c; print sys.executable, sys.prefix, sys.path, imports, json.dump to probe out
- Copy service env vars into plist EnvironmentVariables; env -i from shell is not equivalent to launchd
- Never loop-sleep in a foreground call waiting on probe

## Concepts
- daemon debugging
- launchd
- systemd
- runtime mismatch
- native module ABI
- endpoint isolation

## Files
- `scripts/launchd_ground_truth_probe.sh`

_Importance: 5 · Confidence: 1_
