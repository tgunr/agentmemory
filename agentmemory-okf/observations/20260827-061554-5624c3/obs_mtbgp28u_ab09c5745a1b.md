---
type: CommandRun
title: Installed matplotlib on remote host via SSH pip
description: Remote install succeeded with PATH and pip version warnings only
resource: agentmemory://observation/obs_mtbgp28u_ab09c5745a1b
tags: ["pip install", "matplotlib", "SSH remote execution", "PATH configuration", "Python 3.9", "user-level package install", "commandrun"]
timestamp: 2026-08-27T11:51:08.914472+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

Installed matplotlib remotely on pro.local using the system/Xcode Python 3.9 pip, which succeeded (exit 0) and pulled in numpy and fonttools. Only benign warnings appeared: user scripts installed to /Users/davec/Library/Python/3.9/bin are not on PATH, and pip is outdated (21.2.4 vs 26.0.1). This matters for later plotting scripts because that bin directory may need to be added to PATH and pip upgraded.

## Facts
- Command: ssh pro.local 'python3 -m pip install matplotlib --quiet'
- Exit code 0; no error output
- Remote host is macOS (pro.local), user davec, Python 3.9
- Installed user-level scripts live in /Users/davec/Library/Python/3.9/bin which is not on PATH
- Scripts warned about: f2py, numpy-config, fonttools, pyftmerge, pyftsubset, ttx
- numpy and fonttools were also installed/upgraded as matplotlib dependencies
- pip on remote is version 21.2.4 while 26.0.1 is available; upgrade path is /Applications/Xcode.app/Contents/Developer/usr/bin/python3 -m pip install --upgrade pip
- Remote python3 resolves to the Xcode-bundled developer Python interpreter

## Concepts
- pip install
- matplotlib
- SSH remote execution
- PATH configuration
- Python 3.9
- user-level package install

## Files
- `/Users/davec/Library/Python/3.9/bin`
- `/Applications/Xcode.app/Contents/Developer/usr/bin/python3`

_Importance: 3 · Confidence: 1_
