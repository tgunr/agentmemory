---
type: CommandRun
title: Inspected Basic Pitch ONNX/SavedModel loading and installed tf-keras
description: Diagnostic grep in basic_pitch/inference.py plus pip install tf-keras in /tmp/bp-venv
resource: agentmemory://observation/obs_mtnce4z7_ce47b44ce63a
tags: ["basic_pitch", "ONNX", "TensorFlow SavedModel", "tf-keras", "onnxruntime", "Python virtualenv", "commandrun"]
timestamp: 2026-09-04T19:23:54.928096+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 4
confidence: 1
---
# Summary

A diagnostic command inspected Basic Pitch inference code for ONNX and TensorFlow SavedModel handling, then installed tf-keras into the /tmp/bp-venv virtual environment. This confirms the environment has tf-keras available and shows the relevant Basic Pitch model-loading paths for ONNX and SavedModel files.

## Facts
- grep of /tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/inference.py found imports at line 27 for CT_PRESENT, ICASSP_2022_MODEL_PATH, ONNX_PRESENT, TF_PRESENT, and TFLITE_PRESENT.
- Line 46 imports onnxruntime as ort, and line 75 includes ONNX in a model type enum.
- Line 83 loads models with tf.saved_model.load(str(model_path)); line 86 checks for a saved_model directory containing saved_model.pb or variables.
- Lines 128-131 append ONNX when ONNX_PRESENT and set the model type to ONNX; lines 135-146 handle .onnx paths and report an error if an ONNX file cannot be loaded.
- Line 167 contains a branch for the ONNX model type.
- pip install --quiet tf-keras completed without ERROR and printed "tf-keras installed"; command exit code was 0.

## Concepts
- basic_pitch
- ONNX
- TensorFlow SavedModel
- tf-keras
- onnxruntime
- Python virtualenv

## Files
- `/tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/inference.py`

_Importance: 4 · Confidence: 1_
