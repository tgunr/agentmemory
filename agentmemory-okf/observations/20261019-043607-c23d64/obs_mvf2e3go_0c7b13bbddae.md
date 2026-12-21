---
type: FileRead
title: Read mini-suspend.sh memory-release script
description: Bash script that quits apps and stops Ollama on mini.local
resource: agentmemory://observation/obs_mvf2e3go_0c7b13bbddae
tags: ["macOS memory management", "osascript app quit", "Bash scripting", "Ollama server management", "dry-run script", "fileread"]
timestamp: 2026-10-19T09:41:12.067793+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 2
confidence: 1
---
# Summary

The agent read a macOS Bash script designed to free RAM on mini.local by quitting non-protected apps and stopping Ollama while leaving model servers available. The script includes a host guard, dry-run mode, and protections against unsafe process-killing patterns. This context matters for understanding memory-management automation and restoration behavior.

## Facts
- Script path is /Users/davec/.hermes/scripts/mini-suspend.sh and it is a Bash utility for freeing RAM on mini.local while working remotely from a MacBook.
- It refuses to run unless the lowercased hostname contains mini, exiting with status 2 otherwise.
- Protected apps are Hermes, Finder, and iTerm2; foreground GUI apps are quit unless protected, and curated background/utility apps are also quit.
- Curated background apps include Google Drive, CleanShot X, ScreenFloat, Dropzone 5, PopClip, Paletro, Supercharge, Typinator, Hazel, Raycast, and Paste.
- The script stops Ollama server PIDs matching /usr/local/bin/ollama serve, /Applications/Ollama.app/Contents/Resources/llama-server, or /opt/homebrew/bin/llama-server, excluding grep and hermes processes.
- TurboQuant-MLX, MacMLX, and other background model servers are left running; mini-restore does not automatically restart Ollama.
- It supports --dry-run to print the plan without changes, stores state in $HOME/.hermes/mini-suspend-state.txt, and computes free RAM with vm_stat and sysctl page size.
- It warns against killing backdrop apps with pkill -f in a loop because the pattern can self-match and kill the SSH session.
- The read output was truncated after the start of the quit_app function definition.

## Concepts
- macOS memory management
- osascript app quit
- Bash scripting
- Ollama server management
- dry-run script

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 2 · Confidence: 1_
