---
type: discovery
title: PopClip Hermes extension installed on mini.local only; API server on pve
description: State check across pro.local, mini.local, and pve hosts
resource: agentmemory://observation/obs_mxyk0j9l_bc4d79c50cee
tags: ["PopClip extension", "hermes API server", "multi-host deployment", "discovery"]
timestamp: 2026-12-22T10:21:34.473300+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 4
confidence: 1
---
# Summary

Inspected both Mac hosts to locate the PopClip Hermes extension and the backing API server. mini.local already has the extension installed and a zip in Downloads, while pro.local has neither. The hermes API process is running on pve, so the Macs must reach it remotely rather than via localhost.

## Facts
- mini.local has the Ask-Hermes PopClip extension installed at ~/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext
- mini.local also has ~/Downloads/Hermes.popclipext.zip
- pro.local has no Hermes PopClip extension and no matching project dirs
- The hermes API server (pid 2976847) is listening on 0.0.0.0:8642 on pve
- The 127.0.0.1:8642 check on both Macs returned 000, indicating the API server is not running locally on either Mac (expected, since it runs on pve)

## Concepts
- PopClip extension
- hermes API server
- multi-host deployment

## Files
- `~/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext`

_Importance: 4 · Confidence: 1_
