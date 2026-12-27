---
type: CommandRun
title: Checked Affinity SDK exports and attempted tutorial fetch
description: Ran grep and curl in /tmp/affinity-sdk; tutorial returned 404
resource: agentmemory://observation/obs_mujvj5jf_b7307e760a3d
tags: ["Node.js module.exports", "BlendMode", "FillDescriptor", "HTTP 404 NoSuchKey", "commandrun"]
timestamp: 2026-09-27T13:48:19.269715+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

The command inspected the Affinity SDK source for name accessor methods and BlendMode/FillDescriptor exports, and attempted to download the official Getting Started tutorial HTML. The tutorial fetch failed with an S3-style 404 NoSuchKey error, while fills.js was confirmed to export BlendMode at line 738 and FillDescriptor at line 747.

## Facts
- Exit code 0; no output from grep of get name/set name in descriptioninterface.js
- curl to https://sdk.affinity.studio/33000/js/tutorial-Getting_Started.html returned HTTP 404 NoSuchKey for key "33000/js/tutorial-Getting_Started.html"
- fills.js:738 exports BlendMode via module.exports.BlendMode = BlendMode
- fills.js:747 exports FillDescriptor via module.exports.FillDescriptor = FillDescriptor
- linestyles.js had no matching module.exports lines for BlendMode/FillDescriptor

## Concepts
- Node.js module.exports
- BlendMode
- FillDescriptor
- HTTP 404 NoSuchKey

## Files
- `/tmp/affinity-sdk/descriptioninterface.js`
- `/tmp/affinity-sdk/fills.js`
- `/tmp/affinity-sdk/linestyles.js`
- `/tmp/aff-gs.html`

_Importance: 4 · Confidence: 1_
