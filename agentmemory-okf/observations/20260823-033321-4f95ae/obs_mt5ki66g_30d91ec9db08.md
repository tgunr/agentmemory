---
type: file_write
title: Created suspend-mini.sh to free mini.local RAM
description: Wrote a macOS helper script that quits GUI apps and unloads Ollama while protecting Hermes and Finder.
resource: agentmemory://observation/obs_mt5ki66g_30d91ec9db08
tags: ["macOS shell scripting", "launchd bootout", "Ollama", "GUI app termination", "vm_stat memory calculation", "host guard and dry-run mode", "file_write"]
timestamp: 2026-08-23T08:51:08.870583+00:00
source: agentmemory
session_id: 20260823_033321_4f95ae
importance: 5
confidence: 1
---
# Summary

Created a macOS helper script to maximize available RAM on mini.local by quitting non-protected foreground GUI apps and unloading Ollama launchd jobs. It supports dry-run and keep-ollama modes and refuses to run on non-mini hosts. The goal is to keep the backend driven from a MacBook alive while freeing remote host memory.

## Facts
- Wrote /Users/davec/.hermes/scripts/suspend-mini.sh; output reported 4853 bytes, dirs_created true, verified true, and lint skipped because no linter exists for .sh files.
- The script is a bash utility with shebang and supports --dry-run and --keep-ollama; by default it performs the real suspend operation.
- It refuses to run unless hostname matches *mini* and exits with status 2 otherwise.
- It defines protected GUI apps as Hermes and Finder, discovers foreground GUI apps via System Events, and builds a quit list excluding protected apps.
- Available RAM is computed as pages free plus inactive plus purgeable multiplied by sysctl -n hw.pagesize, then displayed in GiB.
- Ollama launchd jobs are discovered from launchctl list by labels containing ollama and are unloaded with launchctl bootout gui/$(id -u)/label rather than killed, because the jobs have KeepAlive.
- App quitting first sends application quit, waits up to 8 seconds, then kills exact PIDs, waits 2 seconds, and uses kill -9 if still running.
- The script defines state file $HOME/.hermes/suspend-mini-state.json for its operation.

## Concepts
- macOS shell scripting
- launchd bootout
- Ollama
- GUI app termination
- vm_stat memory calculation
- host guard and dry-run mode

## Files
- `/Users/davec/.hermes/scripts/suspend-mini.sh`

_Importance: 5 · Confidence: 1_
