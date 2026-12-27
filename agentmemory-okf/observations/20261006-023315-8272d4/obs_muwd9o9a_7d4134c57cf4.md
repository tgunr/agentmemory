---
type: FileRead
title: Read imgtagplus/vlm.py (Florence-2 VLM adapter)
description: Florence-2 integration for caption-driven tagging with pinned revisions
resource: agentmemory://observation/obs_muwd9o9a_7d4134c57cf4
tags: ["Florence-2", "caption-driven tagging", "transformers version compatibility", "trust_remote_code security", "fileread"]
timestamp: 2026-10-06T07:38:04.170825+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 3
confidence: 1
---
# Summary

The file implements the Florence-2 vision-language model adapter used for caption-driven tagging. It pins model revisions per variant, validates supported transformers versions, and conditionally enables trust_remote_code only for known models. The read was truncated partway through FlorenceTagger.__init__.

## Facts
- File path: imgtagplus/vlm.py
- Module adapts Florence-2 free-form captions into ordered keyword tags and includes compatibility shims for pinned transformers versions.
- FLORENCE_MODEL_REVISIONS pins base to 5ca5edf5bd017b9919c05d08aebef5e4c7ac3bac and large to 21a599d414c4d928c9032694c424fb94458e3594.
- FLORENCE_GENERATION_BEAMS = 3.
- ONNX_MODEL_REVISIONS maps onnx-community Florence ft variants to refs/pr/1.
- _validate_florence_transformers_version raises RuntimeError when transformers is >=5.0.
- _florence_pretrained_kwargs enables trust_remote_code only for known model IDs with pinned revisions; warns otherwise.
- FlorenceTagger is a caption-first tagger; default model_id is microsoft/Florence-2-base.
- Default cache dir is ~/.cache/imgtagplus with a write-access test.

## Concepts
- Florence-2
- caption-driven tagging
- transformers version compatibility
- trust_remote_code security

## Files
- `imgtagplus/vlm.py`

_Importance: 3 · Confidence: 1_
