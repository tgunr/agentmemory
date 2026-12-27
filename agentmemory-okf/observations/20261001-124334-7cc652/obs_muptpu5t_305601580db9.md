---
type: FileRead
title: Read Florence-2 VLM module imgtagplus/vlm.py
description: Caption-driven tagging adapter for Microsoft Florence-2
resource: agentmemory://observation/obs_muptpu5t_305601580db9
tags: ["Florence-2 integration", "caption-driven tagging", "trust_remote_code security", "pinned model revisions", "VLM adapter", "transformers version pinning", "fileread"]
timestamp: 2026-10-01T17:44:08.939378+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read vlm.py, the Florence-2 integration module that converts image captions into ordered keyword tags. It enforces pinned model revisions, validates the transformers version range, and restricts trust_remote_code to known model IDs for security. The FlorenceTagger class is the main runtime adapter backed by Microsoft Florence-2.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/vlm.py
- Module adapts Florence-2 free-form text generation into tag-shaped results for the tagging pipeline
- FLORENCE_MODEL_REVISIONS pins microsoft/Florence-2-base to 5ca5edf5bd017b9919c05d08aebef5e4c7ac3bac and microsoft/Florence-2-large to 21a599d414c4d928c9032694c424fb94458e3594
- ONNX_MODEL_REVISIONS uses refs/pr/1 for onnx-community/Florence-2-base-ft and onnx-community/Florence-2-large-ft
- _validate_florence_transformers_version requires transformers>=4.44.2,<5.0.0 and raises RuntimeError otherwise
- trust_remote_code=True is only enabled for known Florence model IDs with pinned revisions as a security measure
- FlorenceTagger class is a caption-first tagger; default model_id is microsoft/Florence-2-base
- Constructor falls back to ~/.cache/imgtagplus if writable, otherwise local project directory for model storage

## Concepts
- Florence-2 integration
- caption-driven tagging
- trust_remote_code security
- pinned model revisions
- VLM adapter
- transformers version pinning

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/vlm.py`

_Importance: 3 · Confidence: 1_
