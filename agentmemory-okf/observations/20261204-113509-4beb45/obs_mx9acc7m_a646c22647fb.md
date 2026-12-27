---
type: CommandRun
title: Ran inlay investigation prototype over test images
description: Python prototype processed 6 named inputs; 4 ok, 2 fallback
resource: agentmemory://observation/obs_mx9acc7m_a646c22647fb
tags: ["inlay detection", "ring segmentation", "fallback handling", "deterministic random", "vector shape extraction", "commandrun"]
timestamp: 2026-12-04T17:56:34.642326+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 6
confidence: 1
---
# Summary

The prototype ran successfully and evaluated six test images. Four single-region images were fully accepted with ring, region, and vector-shape metrics, while two complex/blank cases fell back with explicit reasons, indicating the detector handles ambiguity and blank inputs gracefully.

## Facts
- Command: /opt/homebrew/Caskroom/miniconda/base/bin/python /Users/davec/.hermes/cache/scratch/inlay_investigation/prototype.py
- Exit code 0, duration ~5179 ms, no error
- Inputs "1", "12", "13", "Circular__e101" returned status "ok" with a single accepted root ring
- Input "1" produced 120 regions, 24.71% selected, 132 vector shapes, frame "70"
- Input "12" produced 72 regions, 48.815% selected, 73 vector shapes, frame "85"
- Input "13" produced 218 regions, 23.02% selected, 234 vector shapes, frame "15A"
- Input "Circular__e101" produced 28 regions, 13.344% selected, 25 vector shapes, frame "84"
- Input "Layered__Panel1__Panel1" returned status "fallback": reason "ambiguous multi-part or edge-touching outer region"; 4 candidate rings, only root 577 accepted (visible_share 0.932)
- Input "MonsteryPodkladki__monsterypodkladki" returned status "fallback": reason "blank"
- All accepted rings reported dominant_share 1.0 and visible_share 1.0; solid stage used deterministic_random=true
- outside_edge_labels was [1] for every ok case

## Concepts
- inlay detection
- ring segmentation
- fallback handling
- deterministic random
- vector shape extraction

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/prototype.py`

_Importance: 6 · Confidence: 1_
