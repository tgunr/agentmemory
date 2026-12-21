---
type: discovery
title: Tagger class and app run logic in imgtagplus
description: inspected imgtagplus/tagger.py and imgtagplus/app.py via grep/sed
resource: agentmemory://observation/obs_muqj3sig_ee6964af7047
tags: ["Tagger class", "zero-shot image tagging", "CLIP ONNX", "onnxruntime", "model precompute_tag_embeddings", "discovery"]
timestamp: 2026-10-02T05:34:50.389477+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Inspected the Tagger class definition and the application run flow to understand how the CLIP-based zero-shot tagger is constructed, how model files are cached, and how app.py wires model loading, image scanning, resource monitoring, and tag embedding precomputation together.

## Facts
- Tagger class defined at line 138 of imgtagplus/tagger.py; zero-shot image tagger backed by CLIP (ONNX)
- Tagger.__init__ signature: (model_dir: Path | None = None, accelerator: str | None = None); default model_dir is ~/.cache/imgtagplus
- onnxruntime imported deferred inside constructor; downloads visual, text, and tokenizer model files from Hugging Face, cached after first run
- app.py run block logs model id, threshold, max_tags, recursive, silent, continue_on_error, log file, and run start time
- app.py discovers images via scan(args.input, recursive=args.recursive), starts a Monitor, then conditionally loads Tagger when model_info["type"] == "tagger"
- Tagger instantiation in app.py: Tagger(model_dir=args.model_dir, accelerator=getattr(args, "accelerator", None)) followed by tagger.precompute_tag_embeddings(TAGS)

## Concepts
- Tagger class
- zero-shot image tagging
- CLIP ONNX
- onnxruntime
- model precompute_tag_embeddings

## Files
- `imgtagplus/tagger.py`
- `imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
