---
type: FileRead
title: Read lines 26-75 of tests/useCases.js
description: Affinity SDK JavaScript test file showing imports and curve jittering use case
resource: agentmemory://observation/obs_mujvmq2i_19543721aec5
tags: ["Affinity SDK", "JavaScript testing", "curve bisecting", "curve jittering", "CommonJS modules", "fileread"]
timestamp: 2026-09-27T13:51:05.846623+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

The agent read a slice of the Affinity SDK's JavaScript use-case tests. The excerpt shows module imports for document, shape, geometry, and colour APIs, plus helper functions for bisecting and jittering curves, and the start of a jitter-curve use case that builds a document with a Cat3 shape and solid fills.

## Facts
- Command extracted lines 26-75 from /tmp/affinity-sdk/tests/useCases.js using sed
- File uses CommonJS require() to import SDK modules: app, nodes, affinity:dom, commands, document, shapes, fills, affinity:common, geometry, linestyle, colours, selections, testUtils, pixelaccessor
- Defines BisectCurves() which splits each curve at parameter 0.5 into curveA and curveB
- Defines JitterCurve() which randomly offsets each curve point by ±50 pixels in x and y
- UseCaseJitterCurve() begins by creating a new A4 empty document, a Cat3 shape, a 2048x2048 rectangle, a red solid fill, and a green line fill

## Concepts
- Affinity SDK
- JavaScript testing
- curve bisecting
- curve jittering
- CommonJS modules

## Files
- `/tmp/affinity-sdk/tests/useCases.js`

_Importance: 4 · Confidence: 1_
