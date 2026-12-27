---
type: file_edit
title: Update SSH connection host to IP address
description: Hermes connections.json pro host changed from pro.local to 192.168.88.128
resource: agentmemory://observation/obs_mtdad5bc_4961e7d66aff
tags: ["connection configuration", "SSH host configuration", "Hermes application config", "file_edit"]
timestamp: 2026-08-28T18:29:27.718221+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

The patch tool replaced the hostname "pro.local" with the IP address "192.168.88.128" in an SSH connection entry within Hermes' connections.json configuration file, likely to use a direct IP connection instead of DNS resolution.

## Facts
- Changed host field from "pro.local" to "192.168.88.128"
- Connection entry: id "pro", kind "ssh", user "davec"
- File modified: /Users/davec/Library/Application Support/Hermes/connections.json
- Patch succeeded, lint status ok

## Concepts
- connection configuration
- SSH host configuration
- Hermes application config

## Files
- `/Users/davec/Library/Application Support/Hermes/connections.json`

_Importance: 4 · Confidence: 1_
