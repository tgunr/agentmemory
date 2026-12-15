---
type: discovery
title: Repository structure and LFS asset inspection
description: Inspecting Git LFS files, PDB symbols, and ML models in OpenWarp
resource: agentmemory://observation/obs_mxolydir_d79a39fd5c10
tags: ["Git LFS", "ONNX models", "PDB files", "git-lfs", "discovery"]
timestamp: 2026-12-15T11:18:11.187847+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 3
confidence: 1
---
# Summary

The agent executed a diagnostic command to audit the repository's large files, specifically checking for Git LFS tracking, PDB debug symbols, and machine learning models. This provides visibility into the project's heavy assets and remote tracking state.

## Facts
- Git LFS version is 3.8.1 (darwin arm64)
- LFS files include Windows PDBs and ONNX models
- Models located in crates/input_classifier/models/onnx/
- FETCH_HEAD contains references to github.com:tgunr/warp and warpdotdev/warp

## Concepts
- Git LFS
- ONNX models
- PDB files
- git-lfs

## Files
- `~/Desktop/OpenWarp/crates/input_classifier/models/onnx/bert_tiny_v1.onnx`
- `~/Desktop/OpenWarp/app/assets/windows/x64/OpenConsole.pdb`

_Importance: 3 · Confidence: 1_
