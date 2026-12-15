---
type: file_edit
title: Update macos-app-diagnostics skill documentation
description: Adding forensic analysis references for macOS 27 Tahoe crashes
resource: agentmemory://observation/obs_mrv3sbg2_a5d0b180cad7
tags: ["macOS crash forensics", "IPS file parsing", "system-XPC signatures", "net-log capture", "macOS 27 Tahoe", "file_edit"]
timestamp: 2026-07-21T20:25:44.685960+00:00
source: agentmemory
session_id: 20260719_072747_b775e9
importance: 4
confidence: 1
---
# Summary

The documentation for the macos-app-diagnostics skill was updated to include advanced forensic procedures. This provides a knowledge base for analyzing specific macOS 27 Tahoe crash patterns and system-XPC signatures.

## Facts
- Added reference to `references/macos27-tahoe-crash-forensics.md`
- Document covers parsing two-object .ips formats and system-XPC crash signatures
- Includes troubleshooting "unexpected crash info version 7" warnings
- Covers using net-log capture and download-page JSON to find newer vendor builds

## Concepts
- macOS crash forensics
- IPS file parsing
- system-XPC signatures
- net-log capture
- macOS 27 Tahoe

## Files
- `SKILL.md`

_Importance: 4 · Confidence: 1_
