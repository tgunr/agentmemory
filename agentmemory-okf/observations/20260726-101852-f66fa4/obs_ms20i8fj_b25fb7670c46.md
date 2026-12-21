---
type: discovery
title: Ollama binary is a symlink into /Applications/Ollama.app
description: Located the actual ollama install path and binary architecture on macOS
resource: agentmemory://observation/obs_ms20i8fj_b25fb7670c46
tags: ["Ollama installation path", "symlink resolution", "macOS app bundle binary", "Mach-O universal binary", "PATH lookup", "discovery"]
timestamp: 2026-07-26T16:28:18.605133+00:00
source: agentmemory
session_id: 20260726_101852_f66fa4
importance: 3
confidence: 1
---
# Summary

The agent verified where Ollama is actually installed on this macOS machine: it is not a Homebrew or system package but a symlink from /usr/local/bin/ollama into the Ollama.app bundle. The binary is a universal Mach-O (x86_64 + arm64), and no alternate copies exist in Homebrew or /usr/bin. This confirms invocations of `ollama` will resolve to the app-bundled version.

## Facts
- which -a ollama returns a single result: /usr/local/bin/ollama
- /usr/local/bin/ollama is a symlink (-> /Applications/Ollama.app/Contents/Resources/ollama), created Nov 12 2024, owned by davec:wheel
- No ollama executables exist at /opt/homebrew/bin/ollama or /usr/bin/ollama
- The binary is a Mach-O universal binary with two architectures: x86_64 and arm64
- PATH already includes the ollama location, so `which ollama` resolves correctly in the session

## Concepts
- Ollama installation path
- symlink resolution
- macOS app bundle binary
- Mach-O universal binary
- PATH lookup

## Files
- `/usr/local/bin/ollama`
- `/Applications/Ollama.app/Contents/Resources/ollama`

_Importance: 3 · Confidence: 1_
