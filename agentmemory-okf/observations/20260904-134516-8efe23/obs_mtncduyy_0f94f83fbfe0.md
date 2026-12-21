---
type: CommandRun
title: Basic Pitch NMP model and onnxruntime availability checked
description: Inspected bundled ICASSP 2022 NMP model directory and verified onnxruntime in /tmp/bp-venv
resource: agentmemory://observation/obs_mtncduyy_0f94f83fbfe0
tags: ["Basic Pitch", "ICASSP 2022 NMP", "onnxruntime", "TensorFlow SavedModel", "Python virtual environment", "commandrun"]
timestamp: 2026-09-04T19:23:41.958979+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 2
confidence: 1
---
# Summary

The command checked the bundled Basic Pitch ICASSP 2022 NMP saved model directory and confirmed the ONNX runtime is available in the project virtual environment. The presence of saved_model.pb and variables indicates a TensorFlow SavedModel-style model bundle is present. This is useful for determining whether Basic Pitch inference can use onnxruntime directly or still needs the bundled TensorFlow assets.

## Facts
- The directory /tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/saved_models/icassp_2022/nmp/ contains saved_model.pb (1,084,140 bytes) and a variables directory, both dated Sep 4 14:22.
- Running /tmp/bp-venv/bin/python reports onnxruntime version 1.29.0.
- The terminal command exited with code 0.

## Concepts
- Basic Pitch
- ICASSP 2022 NMP
- onnxruntime
- TensorFlow SavedModel
- Python virtual environment

## Files
- `/tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/saved_models/icassp_2022/nmp/saved_model.pb`
- `/tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/saved_models/icassp_2022/nmp/variables`

_Importance: 2 · Confidence: 1_
