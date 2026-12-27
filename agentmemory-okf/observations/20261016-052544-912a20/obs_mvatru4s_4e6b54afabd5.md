---
type: WebFetch
title: GitHub issue 15076: runtimed-nightly.exe high CPU/disk while idle on Kilo Desktop 0.1.11
description: Open bug report; runtimed-nightly.exe spawns heavy background activity despite idle state
resource: agentmemory://observation/obs_mvatru4s_4e6b54afabd5
tags: ["runtimed-nightly.exe", "rattler cache", "idle CPU/disk usage", "Kilo Desktop Windows", "notebook-host-telemetry feature flag", "webfetch"]
timestamp: 2026-10-16T10:28:51.914313+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 6
confidence: 1
---
# Summary

Fetched GitHub issue 15076 and remaining comments of issue 14856 to investigate idle CPU/disk activity caused by runtimed-nightly.exe. The issue indicates background rattler/runt environment activity even with notebooks and local model server disabled. The 14856 comment provides a boot log trace useful for correlating feature initialization with the runtime daemon.

## Facts
- Issue #15076 is open: "Kilo Desktop 0.1.11: runtimed-nightly.exe causes high CPU and heavy disk activity while idle"
- Process runtimed-nightly.exe consumes ~50% CPU and ~20-30 MB/s disk writes periodically while Kilo Desktop is idle on Windows 11
- Resource Monitor shows two runtimed-nightly.exe processes accessing AppData\Local\runt-nightly\envs\... and AppData\Local\rattler\cache\...
- Issue persists after disabling "Automatically create environment.yml" under Notebooks and disabling Local Model Server, with no local models configured
- Process terminates immediately when Kilo Desktop closes and system load returns to normal
- Issue #14856 comment by Mohamedhazeem includes main.log boot trace (version 0.1.11, win32 x64) showing feature preparation sequence including notebook, kilo-server (WebMCP on 127.0.0.1:9345, MCP endpoint), kilo-ui, privacy, workspace, browser, marketplace
- Log notes unknown feature flag "notebook-host-telemetry" returning default false

## Concepts
- runtimed-nightly.exe
- rattler cache
- idle CPU/disk usage
- Kilo Desktop Windows
- notebook-host-telemetry feature flag

## Files
- `%APPDATA%\Kilo Desktop\logs\main.log`

_Importance: 6 · Confidence: 1_
