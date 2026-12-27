---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: terminal command ran successfully
resource: agentmemory://observation/obs_mxyrub9x_d6bbd5835467
tags: ["himalaya", "email CLI", "Gmail", "commandrun"]
timestamp: 2026-12-22T14:00:41.109934+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 3
confidence: 1
---
# Summary

The terminal executed himalaya envelope list for the gmail account, returning 20 email headers with subjects, senders, dates, and sizes. The command completed successfully with no errors. The output includes both flagged and unflagged messages from newsletters and personal correspondence.

## Facts
- Command executed: himalaya envelope list -a gmail -s 20 -w 180
- Account: gmail, result limit: 20, display width: 180 columns
- Status: ok, no error, duration: 1572ms
- Output includes email IDs, flags, subjects, from addresses, dates, and sizes
- Senders include Quora, Shapr3D, davec@mac.com, Ground News, WebCatalog, MyMiniFactory, Starlink, Google AI Studio
- Some messages are flagged (* in FLAGS column); dates span 2026-12-21 to 2026-12-22

## Concepts
- himalaya
- email CLI
- Gmail

_Importance: 3 · Confidence: 1_
