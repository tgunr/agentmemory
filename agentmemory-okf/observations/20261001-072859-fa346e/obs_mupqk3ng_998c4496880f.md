---
type: CommandRun
title: PrusaSlicer plugin CLI help explored
description: Terminal command listing available plugin subcommands
resource: agentmemory://observation/obs_mupqk3ng_998c4496880f
tags: ["PrusaSlicer plugin CLI", "plugin bundle signing", "macOS application bundle", "commandrun"]
timestamp: 2026-10-01T16:15:42.457719+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

User invoked PrusaSlicer's plugin help to discover the plugin management interface. The output revealed three subcommands for initializing plugin bundles, generating signing keys, and signing bundles, which defines the plugin distribution workflow.

## Facts
- PrusaSlicer 3.0.0-alpha12 binary is at /Applications/PrusaSlicer-3.0.0-alpha12.app/Contents/MacOS/PrusaSlicer
- Plugin CLI entry: prusa-slicer-launcher plugin [OPTIONS] [SUBCOMMAND]
- Available subcommands: init (bootstrap plugin bundle), keygen (generate new public/private key pair), sign (sign existing plugin bundle)
- Command exit code was 0 with no error

## Concepts
- PrusaSlicer plugin CLI
- plugin bundle signing
- macOS application bundle

## Files
- `/Applications/PrusaSlicer-3.0.0-alpha12.app/Contents/MacOS/PrusaSlicer`

_Importance: 5 · Confidence: 1_
