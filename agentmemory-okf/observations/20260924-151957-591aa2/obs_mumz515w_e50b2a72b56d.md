---
type: CommandRun
title: Checked disk usage and Cargo binary targets in openwarp
description: Ran df -h . and inspected app/Cargo.toml for warp-oss and warp binary definitions
resource: agentmemory://observation/obs_mumz515w_e50b2a72b56d
tags: ["disk space check", "Rust Cargo binary targets", "warp-oss", "warp", "commandrun"]
timestamp: 2026-09-29T17:52:37.411603+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 4
confidence: 1
---
# Summary

The diagnostic showed the working directory's filesystem is nearly full with only 18Gi available. The Cargo inspection confirmed two Rust binary targets in app/Cargo.toml: warp-oss for src/bin/oss.rs and warp for src/bin/local.rs.

## Facts
- The command ran in /Users/davec/Desktop/openwarp.
- The df -h . output line was: /dev/disk3s5 1.8Ti 1.7Ti 18Gi 99% 13M 191M 6% /System/Volumes/Data.
- app/Cargo.toml defines a binary named warp-oss with path src/bin/oss.rs and test = false.
- app/Cargo.toml also defines a binary named warp with path src/bin/local.rs.

## Concepts
- disk space check
- Rust Cargo binary targets
- warp-oss
- warp

## Files
- `/Users/davec/Desktop/openwarp/app/Cargo.toml`

_Importance: 4 · Confidence: 1_
