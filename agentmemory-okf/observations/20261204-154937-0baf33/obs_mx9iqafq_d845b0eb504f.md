---
type: CommandRun
title: Execute Isolated Linux Integration Tests
description: Testing SVG rasterizer, xattrs, and manifest logic
resource: agentmemory://observation/obs_mx9iqafq_d845b0eb504f
tags: ["integration testing", "extended attributes (xattr)", "SVG rasterization", "binary plist", "cache manifest", "commandrun"]
timestamp: 2026-12-04T21:51:22.454781+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 6
confidence: 1
---
# Summary

The agent is running a comprehensive suite of integration tests designed to verify how the system handles extended attributes (xattrs) for metadata, SVG rasterization, and manifest synchronization. This ensures that the 'hermes' system correctly processes tagged assets and maintains cache integrity.

## Facts
- Tests use a specific xattr key: 'user.DosStream.com.apple.metadata:_kMDItemUserTags:$DATA'
- Tests verify macOS-style binary plist tagging on Linux filesystems
- The test suite validates SVG rendering, cache manifest generation, and review file integration
- Includes edge cases for tag removal on file reuse and prevention of stale record leakage

## Concepts
- integration testing
- extended attributes (xattr)
- SVG rasterization
- binary plist
- cache manifest

## Files
- `/tmp/hermes-tagged-tests`

_Importance: 6 · Confidence: 1_
