---
type: CommandRun
title: Inspect ~/.hermes/vault directory contents
description: List vault files and grep for "voip" references
resource: agentmemory://observation/obs_mxeml7zm_bca5c082362d
tags: ["encrypted vault", "terminal command", "grep search", "file listing", "commandrun"]
timestamp: 2026-12-08T11:38:15.346354+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 3
confidence: 1
---
# Summary

A terminal command listed the ~/.hermes/vault directory and searched for "voip" references. The vault contains two files: vault.json.enc (encrypted vault data) and vault.key (encryption key). No files containing "voip" were found, indicating no VOIP-related configuration or data in the vault.

## Facts
- Command: ls ~/.hermes/vault 2>/dev/null | head -40; echo "---"; grep -ril "voip" ~/.hermes/vault 2>/dev/null | head
- Directory ~/.hermes/vault contains: vault.json.enc, vault.key
- Grep for "voip" in ~/.hermes/vault returned no matches
- Command exit code: 0, duration: 269ms, status: ok

## Concepts
- encrypted vault
- terminal command
- grep search
- file listing

## Files
- `~/.hermes/vault/vault.json.enc`
- `~/.hermes/vault/vault.key`
- `~/.hermes/vault`

_Importance: 3 · Confidence: 1_
