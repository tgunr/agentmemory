---
type: CommandRun
title: Viewed model loading code in basic_pitch inference.py
description: sed lines 75-145 of /tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/inference.py
resource: agentmemory://observation/obs_mtnce8zw_c1df033297f6
tags: ["model loading", "ONNX inference", "TensorFlow saved model", "CoreML MLModel", "TensorFlowLite interpreter", "basic_pitch", "commandrun"]
timestamp: 2026-09-04T19:24:00.096594+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 4
confidence: 1
---
# Summary

Inspected lines 75-145 of basic_pitch's inference.py to understand how audio transcription models are loaded. The code tries multiple ML backends (TensorFlow, CoreML, TensorFlowLite, ONNX) in order and falls back if each fails, raising ValueError if none succeed. This matters for understanding model compatibility and deployment options in the basic_pitch pipeline.

## Facts
- Command: sed -n 75,145p /tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/inference.py
- Code shows an ONNX enum auto() member and a Model.__init__ that attempts backend loading in sequence
- Loading priority order: TensorFlow saved model, CoreML MLModel, TensorFlowLite Interpreter, ONNX InferenceSession
- ONNX backend uses ort.InferenceSession with providers=[\"CPUExecutionProvider\"]
- Each backend wraps load attempts in try/except and logs warnings if the file extension matches but loading fails
- Command exit code: 0, no error

## Concepts
- model loading
- ONNX inference
- TensorFlow saved model
- CoreML MLModel
- TensorFlowLite interpreter
- basic_pitch

## Files
- `/tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/inference.py`

_Importance: 4 · Confidence: 1_
