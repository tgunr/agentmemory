---
type: CommandRun
title: Hermes configuration files inspected via terminal
description: Python execute_code catted active-profile.json, connection.json, and connections.json from Hermes app support
resource: agentmemory://observation/obs_muwfzrkr_dc9ee5ca9440
tags: ["Hermes configuration", "SSH connection store", "plaintext token storage", "Hermes 設定ファイル", "commandrun"]
timestamp: 2026-10-06T08:54:20.757761+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 6
confidence: 1
---
# Summary

The agent ran a Python snippet using hermes_tools.terminal to read Hermes configuration JSON files. The output revealed the active profile, a remote API gateway endpoint, and an SSH-based connection list including two remote hosts (pve and pro) with plaintext authentication tokens. This matters because it exposes connection topology and credentials stored without encryption.

## Facts
- Active profile is "default" per active-profile.json
- Connection mode is "local" with remote gateway URL https://api.kilo.ai/api/gateway and authMode "token"
- connections.json version 2 defines three connections: local device, pve (SSH host 10.1.2.1, user davec), and pro (SSH host 192.168.88.128, user davec)
- SSH connection tokens are stored with encoding "plain" (plaintext values present in output)
- Config files located at /Users/davec/Library/Application Support/Hermes/
- Command exited with code 0 and captured 982 bytes of output

## Concepts
- Hermes configuration
- SSH connection store
- plaintext token storage
- Hermes 設定ファイル

## Files
- `/Users/davec/Library/Application Support/Hermes/active-profile.json`
- `/Users/davec/Library/Application Support/Hermes/connection.json`
- `/Users/davec/Library/Application Support/Hermes/connections.json`

_Importance: 6 · Confidence: 1_
