---
type: FileRead
title: Read container detection and home resolution logic in hermes_cli startup
description: Lines 80-140 of _startup_fast.py via sed
resource: agentmemory://observation/obs_mt4mwyov_c4369ba2dcc1
tags: ["container detection", "Hermes home directory resolution", "NixOS container mode routing", "fileread"]
timestamp: 2026-08-22T17:10:52.060133+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 2
confidence: 1
---
# Summary

Read the container-mode detection and Hermes home resolution functions from the CLI startup module. These functions determine whether the agent is running inside a container, whether an active profile overrides the home directory, and how HERMES_HOME is resolved, with container_mode_may_be_active() erring on the side of assuming container mode to avoid printing the wrong version.

## Facts
- File read: ~/.hermes/hermes-agent/hermes_cli/_startup_fast.py lines 80-140
- is_container_startup_environment() checks /.dockerenv, /run/.containerenv, and /proc/1/cgroup for docker/podman/lxc
- active_profile_may_override_home() reads active_profile file and returns True if non-default profile exists
- _resolved_home() returns HERMES_HOME env var or falls back to ~/.hermes
- container_mode_may_be_active() is a conservative probe where false negatives are unacceptable (would print host version instead of container's); skips when HERMES_DEV=1 or already inside a container

## Concepts
- container detection
- Hermes home directory resolution
- NixOS container mode routing

## Files
- `~/.hermes/hermes-agent/hermes_cli/_startup_fast.py`

_Importance: 2 · Confidence: 1_
