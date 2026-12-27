---
type: Search
title: Apple Notes search "E1" exposes credentials and network config
description: mcp__apple_mcp__notes search returned duplicated Cloudflare keys, GitHub tokens, and Proxmox networking details
resource: agentmemory://observation/obs_mtkaxmwp_23fe693538e7
tags: ["secrets exposure", "credential management", "Apple Notes", "Proxmox networking", "search"]
timestamp: 2026-09-02T16:19:46.868563+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 8
confidence: 1
---
# Summary

A search of Apple Notes for "E1" surfaced a note containing duplicated Cloudflare API credentials, multiple GitHub tokens (some redacted, one partially exposed), and detailed Proxmox/Debian network interface configuration including public IPs and bridge setup problems. The presence of plaintext credentials in notes represents a security exposure that should be remediated by rotating exposed keys and moving secrets to a proper vault.

## Facts
- Search query "E1" in Apple Notes returned a note with duplicated CLOUDFLARE_API_KEY and Account ID entries
- Note contains GitHub tokens including HOMEBREW_GITHUB_API_TOKEN, GITHUB_TOKEN_XCODE, GITHUB_TOKEN_ALL_ACCESS, GITHUB_TOKEN_BREW, and GITHUB_TOKEN_XCODE_PAT (partially visible)
- HPERBOLIC_API_KEY entry present but redacted
- Note includes Debian/Proxmox network configuration with public IP 69.8.68.33/21 on eno1, gateway 69.8.64.1, and vmbr0 bridge issues after reboot
- Output was truncated after showing interface details for eno1 through br-46054b60485b

## Concepts
- secrets exposure
- credential management
- Apple Notes
- Proxmox networking

_Importance: 8 · Confidence: 1_
