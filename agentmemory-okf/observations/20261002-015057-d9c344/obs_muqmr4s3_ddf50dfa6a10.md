---
type: CommandRun
title: Inspected make_derived_tag and model loading in imgtagplus
description: grep tags.py lines 311-331 and sed app.py lines 230-330
resource: agentmemory://observation/obs_muqmr4s3_ddf50dfa6a10
tags: ["derived tag vs user tag contract", "tag model loading branch", "imgtagplus/tags.py", "imgtagplus/app.py", "commandrun"]
timestamp: 2026-10-02T07:16:58.223538+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

The command inspected tag record constructors in imgtagplus/tags.py and the model/image scan loop in imgtagplus/app.py. It revealed a strict contract separation: derived tags carry confidence but not confirmed_by, while user tags carry confirmed_by/set_at_utc but not confidence. The app.py excerpt shows tagger model selection between CLIP Tagger and FlorenceTagger based on model type, followed by image discovery and resource monitoring.

## Facts
- make_defined_tag at imgtagplus/tags.py:311 builds a validated derived-tag record with key, label, and confidence
- Derived tags must NOT carry confirmed_by per docstring at tags.py:314
- make_user_tag at tags.py:326 builds a user-tag record carrying confirmed_by and set_at_utc, must NOT carry confidence
- app.py model loading branches: tagger type uses imgtagplus.tagger.Tagger, else uses imgtagplus.vlm.FlorenceTagger with resolved HF model ID
- app.py scans images via scan(args.input, recursive=args.recursive), starts Monitor, loads model based on model_info type

## Concepts
- derived tag vs user tag contract
- tag model loading branch
- imgtagplus/tags.py
- imgtagplus/app.py

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
