---
type: CommandRun
title: Explored Affinity SDK node selection and layers API
description: Searched nodes.js and document.js for selfSelection, layers, and NodeChildren iterability
resource: agentmemory://observation/obs_mujvi4xw_9480b1d42a6a
tags: ["Affinity SDK node selection API", "selfSelection property", "NodeChildren Collection class", "commandrun"]
timestamp: 2026-09-27T13:47:31.840590+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 5
confidence: 1
---
# Summary

Ran grep and sed in /tmp/affinity-sdk to locate selfSelection and layers getters across nodes.js and document.js, and to check whether NodeChildren is iterable. Found the relevant getter definitions and class hierarchy, but the sed command to print NodeChildren body failed due to quoting, so iterability remains unverified.

## Facts
- nodes.js line 446 defines `get selfSelection() {`
- nodes.js line 7612 defines `get layers() {`
- document.js line 616 defines both `get layers() {` and `get selfSelection() {`
- `selfSelection` returns `SelectionsModule.Selection.create(this.document, this)`
- `NodeChildren` class at line 393 extends `NodeChildrenOnly`, which extends `Collection` at line 377
- sed inspection of NodeChildren failed due to shell quoting; Symbol.iterator/length/get presence not confirmed

## Concepts
- Affinity SDK node selection API
- selfSelection property
- NodeChildren Collection class

## Files
- `/tmp/affinity-sdk/nodes.js`
- `/tmp/affinity-sdk/document.js`

_Importance: 5 · Confidence: 1_
