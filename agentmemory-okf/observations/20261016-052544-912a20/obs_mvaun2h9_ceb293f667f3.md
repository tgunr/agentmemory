---
type: CommandRun
title: Inspected Vite build main.js for proxy and scoped fs code
description: Searched /tmp/kilox/app/.vite/build/main.js for function HZ()
resource: agentmemory://observation/obs_mvaun2h9_ceb293f667f3
tags: ["proxy-agent", "Vite build bundle", "Node.js fetch patching", "ScopedFsService", "sandbox path validation", "commandrun"]
timestamp: 2026-10-16T10:53:09.067142+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 4
confidence: 1
---
# Summary

A terminal search of the built Vite bundle main.js located a proxy initialization function HZ and the following scoped filesystem service class. This shows proxy agent patching of fetch/HTTP modules and sandbox path restrictions in the SDK build.

## Facts
- Function HZ() starts at offset 2048942 in main.js.
- HZ imports proxy-agent via pa("proxy-agent"), patches node:http and node:https via Tt, and replaces globalThis.fetch with wt; proxy support is "on", isUseHostProxyEnabled returns true, getProxyURL returns undefined.
- Immediately after HZ, the bundle defines ScopedFsService: UZ checks Error with code; WZ class has resolveSandboxRoot and validates feature ids with Tn.test (throwing Ni "sdk.fs: invalid feature id.") and rejects absolute paths with Ni "sdk.fs paths must be".

## Concepts
- proxy-agent
- Vite build bundle
- Node.js fetch patching
- ScopedFsService
- sandbox path validation

## Files
- `/tmp/kilox/app/.vite/build/main.js`

_Importance: 4 · Confidence: 1_
