---
type: CommandRun
title: Inspected app.py model loading flow and tags.py function definitions
description: Ran sed and grep in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqitzm3_2a8cb88dde32
tags: ["model loading", "tagger", "FlorenceTagger", "CLIP", "tag taxonomy", "merge_tags", "apply_feedback_at_scan", "タクソノミー", "commandrun"]
timestamp: 2026-10-02T05:27:13.031882+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

The command inspected the image processing pipeline's model loading and tag management code. It revealed how imgtagplus resolves tagger vs VLM models (CLIP tagger with embedding precomputation vs FlorenceTagger with Hugging Face IDs), starts resource monitoring, scans images, and handles errors. The tags.py listing shows a taxonomy system with validation, tag construction (user/derived/deletion/override), merging, sidecar handling, and feedback artifact building.

## Facts
- app.py lines 185-260 show model resolution: fallback matches raw HF ID against AVAILABLE_MODELS, defaults to 'clip' if unknown, logs model/threshold/max_tags/silent/continue_on_error
- app.py starts a Monitor resource monitor, discovers images via scan(), then loads Tagger (precomputes TAGS embeddings) for 'tagger' type or FlorenceTagger with resolved HF model_id for VLM type
- Model load failure logs error, stops monitor, returns 1; processing loop initializes xmp_dirs set, success_count, error_count
- tags.py defines at line 195 normalize_key; line 256 TaxonomyError; line 260 label_for; line 268 validate_axis_key; line 279 validate_value_key; line 294 validate_confidence; line 307 _utc_now_iso; line 311 make_derived_tag; line 326 make_user_tag; line 354 make_deletion; line 375 make_override; line 400 _deletion_axis; line 419 merge_tags; line 515 merge_sidecar; line 533 hash_prefix_pattern; line 546 build_feedback_artifact; line 602 apply_feedback_at_scan; line 655 iter_axi (truncated)

## Concepts
- model loading
- tagger
- FlorenceTagger
- CLIP
- tag taxonomy
- merge_tags
- apply_feedback_at_scan
- タクソノミー

## Files
- `imgtagplus/app.py`
- `imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
