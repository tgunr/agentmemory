---
type: CommandRun
title: Check Rust environment and Git LFS status
description: Inspecting development toolchains and large file assets in OpenWarp
resource: agentmemory://observation/obs_mxoofy8z_66efea6acb2c
tags: ["rustup toolchains", "git lfs", "aarch64-apple-darwin", "ONNX models", "commandrun"]
timestamp: 2026-12-15T12:27:50.435848+00:00
source: agentmemory
session_id: local-ace358094bb9d15b629589b369ccdc8f914f6d692b44d114089f490b1c6891ff
importance: 3
confidence: 1
---
# Summary

The command was executed to verify the Rust compiler/cargo versions, active rustup toolchains, and the presence/state of Git LFS files. This establishes the baseline development environment for the OpenWarp project.

## Facts
- Rust toolchain 1.100.1-aarch64-apple-darwin is currently active
- Rust binaries are located in /opt/homebrew/bin/
- Git LFS version 3.8.0 is installed
- There are 7 Git LFS tracked files in the repository
- LFS files include .pdb and .onnx assets

## Concepts
- rustup toolchains
- git lfs
- aarch64-apple-darwin
- ONNX models

## Files
- `app/assets/windows/arm64/OpenConsole.pdb`
- `app/assets/windows/arm64/conpty.pdb`
- `app/assets/windows/x64/OpenConsole.pdb`
- `app/assets/windows/x64/conpty.pdb`
- `crates/input_classifier/models/onnx/bert_tiny_v1.onnx`

_Importance: 3 · Confidence: 1_
