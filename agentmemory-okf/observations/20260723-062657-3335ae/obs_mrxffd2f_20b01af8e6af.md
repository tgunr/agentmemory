---
type: Observation
title: Loaded Hermes Desktop Electron app skill
description: Skill view for apps/desktop covering renderer builds, asar repack, and gateway probing
resource: agentmemory://observation/obs_mrxffd2f_20b01af8e6af
tags: ["Electron desktop app", "React and Vite renderer", "asar repack and atomic swap", "WebSocket JSON-RPC gateway probe", "desktop UI debugging", "observation"]
timestamp: 2026-07-23T11:27:08.004289+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 6
confidence: 1
---
# Summary

The skill was loaded to guide debugging and shipping fixes for the Hermes Desktop Electron app. It distinguishes quick renderer repack workflows from full electron-builder builds and explains how to query the live WebSocket JSON-RPC gateway when UI data is wrong. This is useful because persisted order arrays and reconcile effects can create feedback loops, so observed gateway data is decisive.

## Facts
- Hermes Desktop is an Electron app under hermes-agent/apps/desktop; renderer is React plus Vite bundled into app.asar and dist, with a Python serve/gateway child providing JSON-RPC over WebSocket.
- For a quick renderer fix without electron-builder, run npm run build, back up release/mac-arm64/Hermes.app/Contents/Resources/app.asar, extract it with @electron/asar, replace dist, repack, and atomically swap the asar.
- A plain asar pack can be about 46 MB versus the old electron-builder-compressed about 9 MB app.asar; this size jump is normal and should be verified with asar list for dist/assets/index- files.
- To inspect live gateway data, find the serve child PID, read HERMES_DASHBOARD_SESSION_TOKEN from its environment, probe loopback listen ports with scripts/probe_gateway.py, and query ws://127.0.0.1 port /api/ws with the token using newline-delimited JSON-RPC.
- The gateway emits a gateway.ready preamble frame before the result frame keyed by the request id; treating the preamble as the result reads as None.

## Concepts
- Electron desktop app
- React and Vite renderer
- asar repack and atomic swap
- WebSocket JSON-RPC gateway probe
- desktop UI debugging

## Files
- `hermes-agent/apps/desktop`
- `release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `scripts/probe_gateway.py`
- `references/asar-repack.md`

_Importance: 6 · Confidence: 1_
