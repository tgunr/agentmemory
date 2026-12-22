---
type: CommandRun
title: Installed pdfplumber via pip on pro.local
description: Remote install succeeded with only PATH/pip-version warnings; exit code 0
resource: agentmemory://observation/obs_mtbhawfy_be0e2660f737
tags: ["pip install", "pdfplumber", "PDF parsing", "SSH remote command", "PATH configuration warning", "commandrun"]
timestamp: 2026-08-27T12:08:07.813033+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

The agent installed the pdfplumber Python library on the remote host pro.local to enable PDF parsing. The install completed successfully (exit code 0), but pip warned that installed console scripts live in a non-PATH directory and that the pip version is outdated, so future tool invocations may need explicit paths or a pip upgrade.

## Facts
- Command run: ssh pro.local 'python3 -m pip install pdfplumber --quiet'
- Exit code 0 with no errors; pdfplumber installed successfully on host pro.local
- pip installed scripts normalizer, pypdfium2, and pdfplumber into /Users/davec/Library/Python/3.9/bin, which is not on PATH
- Local pip version is 21.2.4 while 26.0.1 is available; upgrade suggested via /Applications/Xcode.app/Contents/Developer/usr/bin/python3 -m pip install --upgrade pip

## Concepts
- pip install
- pdfplumber
- PDF parsing
- SSH remote command
- PATH configuration warning

## Files
- `/Users/davec/Library/Python/3.9/bin`

_Importance: 3 · Confidence: 1_
