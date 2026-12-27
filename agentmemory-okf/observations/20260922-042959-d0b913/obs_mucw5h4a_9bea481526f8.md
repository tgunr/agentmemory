---
type: CommandRun
title: Probed NSWindow private resize selectors on macOS 27
description: Compiled and ran Objective-C probe to test _resizeDirectionForMouseLocation: availability and behavior
resource: agentmemory://observation/obs_mucw5h4a_9bea481526f8
tags: ["private selector probing", "NSWindow resize direction", "macOS AppKit private API", "commandrun"]
timestamp: 2026-09-22T16:31:17.474331+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

An Objective-C probe was compiled and executed to verify the availability and return behavior of the private NSWindow selector _resizeDirectionForMouseLocation:. The probe confirmed the selector exists on macOS 27.0.0 and returns distinct values for center (-1), corner (5), and edge (0) mouse locations, supporting detection of resize direction via this private API.

## Facts
- _resizeDirectionForMouseLocation: selector exists on NSWindow and responds YES
- _resizeEdgeForMouseLocation:, _resizeDirectionForEvent:, _isResizable respond NO; styleMask responds YES
- Return values for mouse locations: center=-1, corner=5, edge=0
- Test window styleMask = 15, NSWindowStyleMaskResizable bit (0x8) is set
- macOS version reported as 27.0.0
- Probe compiled with clang -framework AppKit -framework Foundation -fobjc-arc

## Concepts
- private selector probing
- NSWindow resize direction
- macOS AppKit private API

## Files
- `/tmp/hermes-verify-probe.m`
- `/tmp/hermes-verify-probe`

_Importance: 5 · Confidence: 1_
