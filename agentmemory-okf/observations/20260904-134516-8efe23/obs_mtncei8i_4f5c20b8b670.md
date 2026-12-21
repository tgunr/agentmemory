---
type: CommandRun
title: Verified Basic Pitch saved model loads with legacy Keras
description: TensorFlow model loading test in /tmp/bp-venv
resource: agentmemory://observation/obs_mtncei8i_4f5c20b8b670
tags: ["TensorFlow saved model", "Keras legacy backend", "Basic Pitch audio model", "model loading verification", "commandrun"]
timestamp: 2026-09-04T19:24:12.112053+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

Ran a TensorFlow import and saved-model load test using the legacy Keras backend in the basic_pitch virtual environment. The ICassP 2022 NMP model loaded without error and returned a _UserObject, confirming the saved model is compatible with the installed tf_keras backend.

## Facts
- Set TF_USE_LEGACY_KERAS=1 and ran /tmp/bp-venv/bin/python to import tensorflow
- Keras backend resolved to tf_keras.api._v2.keras
- Loaded saved model from /tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/saved_models/icassp_2022/nmp
- Model instantiated successfully as _UserObject
- Command exit code was 0 with no errors

## Concepts
- TensorFlow saved model
- Keras legacy backend
- Basic Pitch audio model
- model loading verification

## Files
- `/tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/saved_models/icassp_2022/nmp`

_Importance: 5 · Confidence: 1_
