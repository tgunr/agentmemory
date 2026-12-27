---
type: FileRead
title: Read ImgTagPlus app.py main orchestrator
description: First 400 lines of the ImgTagPlus CLI pipeline orchestrator
resource: agentmemory://observation/obs_muq3q4kg_e6718c1ae572
tags: ["ImgTagPlus", "Python CLI orchestration", "image tagging pipeline", "XMP metadata writing", "vector rasterization", "interactive error prompting", "threading timeout input", "fileread"]
timestamp: 2026-10-01T22:24:18.588235+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Reading app.py revealed ImgTagPlus's main orchestration module, which coordinates scanning, tagging, metadata writing, monitoring, and error handling. The visible code defines tagger invocation helpers, runtime formatting, and interactive continue-on-error logic, while the run() pipeline itself is truncated.

## Facts
- The file is the main orchestrator for ImgTagPlus, tying together scanning, tagging, metadata writing, monitoring, and error handling into a single run() function called by the CLI.
- Imports include argparse, logging, threading, time, datetime, Path, and typing Callable/Optional, plus package logger and modules for converter, metadata write_xmp, Monitor, profiler AVAILABLE_MODELS, scanner scan, and tags TAGS.
- Converter imports include DEFAULT_RASTER_PX, VECTOR_EXTENSIONS, ConversionError, UnsupportedVectorError, VectorFormatError, and rasterize_vector.
- _tag_with(tagger, image_path, args) returns a list of tag and score tuples; when tagger has precompute_tag_embeddings it calls tag_image with tags=TAGS, threshold=args.threshold, and max_tags=args.max_tags, otherwise it calls tag_image with max_tags only.
- _format_runtime(seconds) formats elapsed time as zero-padded HH:MM:SS.
- _prompt_on_error(message, timeout, silent, continue_on_error) returns True to continue or False to abort; it skips prompting when continue_on_error is set, aborts in silent mode, and otherwise uses a daemon input thread with a timeout that auto-continues, treating n/no as abort.
- run(args, progress_callback) is declared to execute the full tagging pipeline and return an int; the tool output was truncated before the full implementation was shown.

## Concepts
- ImgTagPlus
- Python CLI orchestration
- image tagging pipeline
- XMP metadata writing
- vector rasterization
- interactive error prompting
- threading timeout input

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
