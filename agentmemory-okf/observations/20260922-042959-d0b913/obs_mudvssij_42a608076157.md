---
type: Search
title: Cargo feature handling found in openwarp run script
description: Searched /Users/davec/Work/openwarp/script/run for cargo|--features|--bin|profile
resource: agentmemory://observation/obs_mudvssij_42a608076157
tags: ["shell script", "cargo features", "feature flag migration", "cargo run --bin", "search"]
timestamp: 2026-09-23T09:09:11.896780+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A file search located how the openwarp run shell script manages Cargo features. It intercepts deprecated --features flags, warns users, translates them into environment variables for warp-channel-config, and ultimately calls cargo run --bin with the resolved feature set.

## Facts
- File searched: /Users/davec/Work/openwarp/script/run
- Pattern matched 10 times across lines 7, 10, 52, 79, 125, 126, 138, 153, 155, 157
- Script intercepts legacy --features entries and maps them to environment variables read by warp-channel-config
- cargo run --bin $WARP_BIN_NAME --features "$FEATURES" is invoked for both internal and OSS builds
- Removed cargo features trigger a note telling users to set an env var=1 instead

## Concepts
- shell script
- cargo features
- feature flag migration
- cargo run --bin

## Files
- `/Users/davec/Work/openwarp/script/run`

_Importance: 5 · Confidence: 1_
