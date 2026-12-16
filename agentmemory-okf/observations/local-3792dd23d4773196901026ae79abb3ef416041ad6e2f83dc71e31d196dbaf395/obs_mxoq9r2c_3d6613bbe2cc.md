---
type: CommandRun
title: Check Metal toolchain and Git LFS status
description: Environment diagnostic for Metal and large file tracking
resource: agentmemory://observation/obs_mxoq9r2c_3d6613bbe2cc
tags: ["Metal Toolchain", "xcodebuild", "Git LFS", "macOS development", "commandrun"]
timestamp: 2026-12-15T13:19:00.420076+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 5
confidence: 1
---
# Summary

The command diagnosed the local development environment, revealing that the Metal toolchain is missing despite Xcode being present. It also confirmed that Git LFS is correctly tracking model files and Windows assets.

## Facts
- Metal Toolchain is uninstalled (status: uninstalled).
- xcrun metal fails with error: missing Metal Toolchain.
- xcodebuild component MetalToolchain needs to be downloaded via 'xcodebuild -downloadComponent MetalToolchain'.
- Git LFS is active in ~/Work/OpenWarp, tracking .pdb and .onnx files.

## Concepts
- Metal Toolchain
- xcodebuild
- Git LFS
- macOS development

## Files
- `app/assets/windows/arm64/OpenConsole.pdb`
- `crates/input_classifier/models/onnx/bert_tiny_v1.onnx`

_Importance: 5 · Confidence: 1_
