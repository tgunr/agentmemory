---
type: Search
title: Found architecture target definitions in macOS bundle script
description: Searched script/macos/bundle for INTEL_TARGET, ARM_TARGET, INTEL_ARCH, ARM_ARCH, DEFAULT_ARCH
resource: agentmemory://observation/obs_mudwh8d0_50a7413c44cd
tags: ["macOS bundle build script", "Rust target triple", "cross-compilation architecture configuration", "search"]
timestamp: 2026-09-23T09:28:12.179203+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A search_files call found architecture and target triple definitions in the macOS bundle script. The script defines Intel x86_64 and ARM aarch64 targets with Apple Darwin triplets, plus a DEFAULT_ARCH that queries rustc at runtime for the host architecture.

## Facts
- File /Users/davec/Work/openwarp/script/macos/bundle contains 5 matching lines (58-62)
- INTEL_ARCH="x86_64" and INTEL_TARGET="$INTEL_ARCH-apple-darwin"
- ARM_ARCH="aarch64" and ARM_TARGET="$ARM_ARCH-apple-darwin"
- DEFAULT_ARCH="$(rustc --print cfg | grep target_arch)"

## Concepts
- macOS bundle build script
- Rust target triple
- cross-compilation architecture configuration

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 5 · Confidence: 1_
