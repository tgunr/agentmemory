---
type: FileRead
title: Read macOS signing and Linux sandbox code from main_desktop.py
description: read_file at offset 1140, limit 110 on Hermes desktop CLI
resource: agentmemory://observation/obs_mxm9qlns_d271f5f00936
tags: ["macOS code signing", "Electron app bundle update", "Linux user namespace sandbox", "apparmor_restrict_unprivileged_userns", "CSC_IDENTITY_AUTO_DISCOVERY", "fileread"]
timestamp: 2026-12-13T20:00:40.744117+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

Read a section of the Hermes desktop CLI covering macOS app update installation (staging, atomic swap, rollback backup) and platform-specific signing/sandbox handling. The macOS signing function disables automatic certificate discovery to preserve notarized signatures during local rebuilds, while the Linux functions detect when userns sandboxing is broken by apparmor restrictions and when it works via unshare probing.

## Facts
- Read from /Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py, status ok, no error
- Lines 1140-1157 show macOS app bundle update logic: staging copy to .hermes-update-new, swap-in with .hermes-update-old backup, problem collection on OSError/CalledProcessError
- _force_adhoc_macos_signing sets CSC_IDENTITY_AUTO_DISCOVERY=false to prevent electron-builder from grabbing keychain certs or clobbering notarized signatures; no-op for non-darwin, source_mode, or when real identity/pinned
- _desktop_linux_needs_no_sandbox returns True when ELECTRON_DISABLE_SANDBOX=1 or apparmor_restrict_unprivileged_userns=1 on non-root Linux; False for root
- _desktop_linux_userns_sandbox_available probes unshare --user --map-root-user true; fails closed if unshare missing or probe fails
- Output was truncated at line ~1204

## Concepts
- macOS code signing
- Electron app bundle update
- Linux user namespace sandbox
- apparmor_restrict_unprivileged_userns
- CSC_IDENTITY_AUTO_DISCOVERY

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py`

_Importance: 3 · Confidence: 1_
