---
type: Error
title: basic-pitch model load failure in stems_to_midi.py
description: Background process proc_435f23998aec exited with code 1 while converting stems to MIDI
resource: agentmemory://observation/obs_mtncdpcz_41a4c81930cb
tags: ["basic-pitch", "audio-to-MIDI conversion", "TensorFlow saved model loading", "TFLite interpreter deprecation", "error"]
timestamp: 2026-09-04T19:23:34.649029+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 6
confidence: 1
---
# Summary

A background Python script attempted to convert audio stems to MIDI using basic-pitch, but the model initialization failed immediately due to a TensorFlow/TFLite incompatibility. This blocks the stems-to-MIDI workflow until the basic-pitch model or its dependencies are fixed.

## Facts
- The script /tmp/stems_to_midi.py failed at line 13 when calling Model(ICASSP_2022_MODEL_PATH).
- Error: could not load TensorFlow saved model at /tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/saved_models/icassp_2022/nmp, with AttributeError: '_UserObject' object has no attribute 'add_slot'.
- basic-pitch reported that TensorFlow, TensorFlowLite and ONNX are installed, but the model could not be loaded into any of them.
- Warnings showed Coremltools and tflite-runtime are not installed, and tf.lite.Interpreter is deprecated in favor of ai_edge_litert.
- Process exited with code 1 and reason exited after a 180 second wait on session proc_435f23998aec.

## Concepts
- basic-pitch
- audio-to-MIDI conversion
- TensorFlow saved model loading
- TFLite interpreter deprecation

## Files
- `/tmp/stems_to_midi.py`
- `/tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/saved_models/icassp_2022/nmp`
- `/tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/inference.py`

_Importance: 6 · Confidence: 1_
