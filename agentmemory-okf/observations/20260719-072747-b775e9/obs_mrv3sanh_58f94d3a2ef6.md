---
type: file_edit
title: Update macos-app-diagnostics skill documentation
description: Patching SKILL.md with critical macOS diagnostic rules
resource: agentmemory://observation/obs_mrv3sanh_58f94d3a2ef6
tags: ["macOS diagnostics", "SwiftShader", ".ips crash reports", "XPC service", "Metal GPU", "file_edit"]
timestamp: 2026-07-21T20:25:43.656033+00:00
source: agentmemory
session_id: 20260719_072747_b775e9
importance: 5
confidence: 1
---
# Summary

The documentation for the macos-app-diagnostics skill was updated to include specific technical constraints regarding SwiftShader, .ips file parsing, XPC service crashes, and version discovery methods. These additions prevent common diagnostic mistakes when debugging macOS applications.

## Facts
- SwiftShader is a no-op on macOS; use --disable-gpu for Metal issues.
- .ips crash reports contain two JSON objects (metadata + crash data) requiring special parsing to avoid "Extra data" errors.
- System XPC crashes (e.g., openAndSavePanelService) are OS-level bugs, not application bugs.
- Version endpoints like /v1/app/version often return 401; use vendor download page JSON instead.

## Concepts
- macOS diagnostics
- SwiftShader
- .ips crash reports
- XPC service
- Metal GPU

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
