---
type: Search
title: Git grep for secure_storage service_name references in openwarp
description: Searching crates/warpui_extras/src/secure_storage/mod.rs for open_secure_storage and service_name
resource: agentmemory://observation/obs_mudw13dh_73828cb3bbe2
tags: ["secure storage", "service_name", "singleton model registration", "search"]
timestamp: 2026-09-23T09:15:39.219769+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Searched the secure_storage module in openwarp for references to open_secure_storage and service_name. The file exposes register, register_noop, and register_with_dir functions that construct SecureStorage instances with a service name, but no "open_secure_storage" symbol was found.

## Facts
- File: crates/warpui_extras/src/secure_storage/mod.rs
- register(service_name, ctx) adds a singleton model wrapping imp::SecureStorage::new(service_name)
- register_noop(service_name, ctx) adds a singleton model wrapping noop::SecureStorage::new(service_name)
- register_with_dir(service_name, storage_dir, ctx) uses imp::SecureStorage::new_with_path(service_name, storage_dir)
- No matches for "open_secure_storage" found in the file; only "service_name" references matched

## Concepts
- secure storage
- service_name
- singleton model registration

## Files
- `crates/warpui_extras/src/secure_storage/mod.rs`

_Importance: 3 · Confidence: 1_
