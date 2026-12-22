---
type: CommandRun
title: Fetched GitHub issue #14856: Kilo Desktop not opening on Windows
description: Retrieved issue body and comments via GitHub API and curl
resource: agentmemory://observation/obs_mvatra4i_30df92b99462
tags: ["GitHub issue", "Kilo Desktop", "Bug report", "Windows 11", "App logs", "commandrun"]
timestamp: 2026-10-16T10:28:25.982126+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

Fetched GitHub issue #14856 and its comments to gather context on a Kilo Desktop startup failure on Windows 11. The issue describes the app failing to launch via double-click, right-click open, or Run as Admin, even after clean reinstall. Maintainer asked for logs; the reporter shared main.log showing the boot sequence but the capture was truncated before any failure point.

## Facts
- Issue #14856 in Kilo-Org/kilocode, state: open, created 2026-10-06T15:39:10Z
- Title: "[BUG] Kilo Desktop not able to open"
- OS: Windows 11 x64, terminal: PowerShell
- Reporter has VS Code Kilo extension 7.8.3 and Kilo CLI 7.8.3 installed
- Kilo Desktop version 0.1.11, packaged=true, platform=win32, arch=x64
- App logs show boot sequence: splash created, kilo-server on 127.0.0.1:9345, MCP endpoint on http://127.0.0.1:57816/mcp, features preparing
- Log output was truncated; no error/warn lines visible in captured portion
- Maintainer MihaelaStoica requested app log (%APPDATA%\Kilo Desktop\logs\main.log) and installer log (%LOCALAPPDATA%\KiloDesktop\SquirrelSetup.log)

## Concepts
- GitHub issue
- Kilo Desktop
- Bug report
- Windows 11
- App logs

## Files
- `https://api.github.com/repos/Kilo-Org/kilocode/issues/14856`
- `https://api.github.com/repos/Kilo-Org/kilocode/issues/14856/comments`

_Importance: 5 · Confidence: 1_
