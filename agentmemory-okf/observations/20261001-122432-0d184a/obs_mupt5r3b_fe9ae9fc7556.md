---
type: Search
title: Search for model/threshold/max_tags settings in imgtagplus
description: Regex search across *.py files in imgtagplus returned 58 matches (truncated)
resource: agentmemory://observation/obs_mupt5r3b_fe9ae9fc7556
tags: ["tag_image API parameters", "threshold default 0.25", "max_tags default 20", "Textual TUI widgets (Input, Switch, query_one)", "CLI argument parsing", "DEFAULT_MODEL / MODEL_ID configuration", "search"]
timestamp: 2026-10-01T17:28:31.844069+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 3
confidence: 1
---
# Summary

A search for model defaults and threshold/max_tags configuration across the imgtagplus Python sources surfaced matches in app.py, tui.py, and tagger.py. It confirmed the default threshold of 0.25 and max_tags of 20 in the Textual TUI, and the two tag_image invocation paths in the CLI (with and without tags/threshold). Results were truncated at 58 matches, so full model-ID/default-model definitions were not yet visible.

## Facts
- Pattern searched: (DEFAULT_MODEL|default.*model|threshold.*=|max_tags.*=|MODEL_ID) with context=2, limit=30, output_mode=content, file_glob=*.py
- Total count is 58 matches; results truncated (hint: use offset=30 or narrow pattern)
- app.py lines 189-193: tagger.tag_image(img_path, tags=TAGS, threshold=args.threshold, max_tags=args.max_tags)
- app.py lines 196-199: else branch calls tagger.tag_image(img_path, max_tags=args.max_tags) without tags/threshold
- tui.py lines 291-293: threshold parsed via float(self.query_one("#opt-threshold", Input).value), falls back to 0.25 on ValueError
- tui.py lines 296-298: max_tags parsed via int(self.query_one("#opt-max-tags", Input).value), falls back to 20 on ValueError
- tui.py lines 300-308: recursive from "#opt-recursive" Switch; trailing call passes input=Path(path_str), recursive, threshold, max_tags, silent=False, continue_on_error=True
- tagger.py line 242: tag_image signature starts with image_path: Path (rest truncated)

## Concepts
- tag_image API parameters
- threshold default 0.25
- max_tags default 20
- Textual TUI widgets (Input, Switch, query_one)
- CLI argument parsing
- DEFAULT_MODEL / MODEL_ID configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 3 · Confidence: 1_
