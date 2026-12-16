---
type: CommandRun
title: Search for secure_storage_service_name usage
description: Investigating how launch modes affect secure storage service names
resource: agentmemory://observation/obs_mxosd4g6_682ba0c75bd6
tags: ["Rust Cow", "LaunchMode pattern", "secure storage service name", "TUI_SECURE_STORAGE_SERVICE_SUFFIX", "commandrun"]
timestamp: 2026-12-15T14:17:36.966252+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The user searched for usages and definitions of `secure_storage_service_name` to understand its implementation. The search revealed that the service name is modified specifically for the TUI launch mode by adding a suffix.

## Facts
- The function `secure_storage_service_name` returns a `Cow<str>` based on the `LaunchMode`.
- When `LaunchMode` is `Tui`, it appends `TUI_SECURE_STORAGE_SERVICE_SUFFIX` to the `data_domain`.
- For all other modes (`App`, `CommandLine`, `Test`, `RemoteServerProxy`, `RemoteServerDaemon`), it returns the `data_domain` as borrowed.
- The service name is used in `warpui_extras::secure_storage` registration calls in `app/src/lib.rs`.

## Concepts
- Rust Cow
- LaunchMode pattern
- secure storage service name
- TUI_SECURE_STORAGE_SERVICE_SUFFIX

## Files
- `app/src/lib.rs`
- `app/src/lib_tests.rs`

_Importance: 5 · Confidence: 1_
