---
type: FileRead
title: Read app.py image tagging loop and run summary
description: Lines 161 onward of app.py cover model-load error handling, per-image tagging, XMP writing, and summary output
resource: agentmemory://observation/obs_mupvpqae_61c5b016b956
tags: ["Python CLI", "image tagging", "XMP metadata", "CLIP tagger", "Florence-2 VLM", "error handling", "progress callback", "fileread"]
timestamp: 2026-10-01T18:40:03.151943+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

The read exposes the main CLI loop for ImgTagPlus: load or use an AI tagger, tag each image, write XMP metadata, handle per-image failures with optional prompts, and print a final summary. It shows the conditional tagger API between embedding-based taggers and Florence-2 VLMs, which is important for understanding how options are passed. The output is truncated, so later summary lines are not visible.

## Facts
- read_file was called on /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py with offset 161 and limit 115; returned output was truncated after line 257.
- The snippet starts inside a model-loading call passing model_id=hf_model_id, model_dir=args.model_dir, and accelerator=getattr(args, 'accelerator', None).
- Model loading failure is caught; code logs 'Failed to load AI model: %s' with exc_info=True, calls monitor.stop(), and returns 1.
- For each image, it calls progress_callback(idx, len(images), str(img_path)); callback exceptions are logged as warnings and do not stop processing.
- Tagging branch: if tagger has precompute_tag_embeddings, it calls tag_image with tags=TAGS, threshold=args.threshold, and max_tags=args.max_tags; otherwise it calls tag_image with only max_tags=args.max_tags, matching Florence-2 VLM behavior that ignores threshold/tags.
- Results are converted to tag_names; log.info reports count and first 10 tags with an ellipsis if more than 10, and log.debug reports full results.
- write_xmp receives img_path, tag_names, output_dir=args.output_dir, and overwrite=getattr(args, 'overwrite', False); the output parent directory is added to xmp_dirs and success_count is incremented.
- Per-image errors increment error_count, log with exc_info, and call _prompt_on_error with the error message, timeout=args.input_timeout, silent=args.silent, and continue_on_error=args.continue_on_error; if it does not continue, it logs 'Aborting at user request.' and breaks the loop.
- After the loop, monitor.stop() returns stats; runtime is formatted with _format_runtime(time.monotonic() - run_started_monotonic); the summary includes a 60-character separator, 'ImgTagPlus — Run Summary', processed/error counts, runtime, stats.summary(), and sorted xmp_dirs when present.

## Concepts
- Python CLI
- image tagging
- XMP metadata
- CLIP tagger
- Florence-2 VLM
- error handling
- progress callback

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
