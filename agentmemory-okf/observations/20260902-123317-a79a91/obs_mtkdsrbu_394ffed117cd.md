---
type: file_edit
title: Fix Swift Vision framework method call in ocr.swift
description: Changed VNRecognizeTextRequest type method call to instance method call
resource: agentmemory://observation/obs_mtkdsrbu_394ffed117cd
tags: ["Swift", "Vision framework", "instance method vs type method", "file_edit"]
timestamp: 2026-09-02T17:39:58.164626+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 5
confidence: 1
---
# Summary

A patch fixed a Swift issue in /private/tmp/tt/ocr.swift by changing a type-level method call to an instance method call on VNRecognizeTextRequest. The supportedRecognitionLanguages() method requires an instance of VNRecognizeTextRequest, so parentheses were added to create the instance before invocation.

## Facts
- File edited: /private/tmp/tt/ocr.swift
- Changed VNRecognizeTextRequest.supportedRecognitionLanguages() to VNRecognizeTextRequest().supportedRecognitionLanguages()
- Added parentheses to instantiate VNRecognizeTextRequest before calling instance method
- Patch applied successfully via patch tool
- Linting skipped: no linter for .swift files

## Concepts
- Swift
- Vision framework
- instance method vs type method

## Files
- `/private/tmp/tt/ocr.swift`

_Importance: 5 · Confidence: 1_
