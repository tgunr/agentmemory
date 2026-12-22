---
type: conversation
title: Freefall install: replaced symlink idea with make install and default Developer ID signing
description: User asked to send a link to the build; assistant explained why symlinks break and added make install instead
resource: agentmemory://observation/obs_mxxjd92o_8dd6a8fb08aa
tags: ["make install", "Developer ID code signing", "codesign --verify --deep --strict", "TCC", "LaunchServices", "build automation", "conversation"]
timestamp: 2026-12-21T17:15:42Z
source: agentmemory
session_id: hermes-45e51d7be067d169b5683df8f3500d19a6f260e837febdcc2807c4f2ff72c5f9
importance: 5
confidence: 1
---
# Summary

The user wanted Freefall to send a link to its build, but the assistant explained symlinks/aliases would break under make clean, TCC/LaunchServices resolution, and app updater writes. Instead, a make install target was added and verified, codesigning with Developer ID by default via ~/.zshrc.local, ensuring byte-identical installs and a single registered LaunchServices path.

## Facts
- Symlink or Finder alias from /Applications/Freefall.app to ~/Work/freefall/app/build/Freefall.app was rejected for three reasons: make clean deletes the installed app, TCC and LaunchServices resolve the target path (not /Applications), and the app updater plus brain.json would write into the repo working tree.
- Added make install target that builds, quits the running copy, installs to /Applications/Freefall.app, re-registers with LaunchServices, and verifies via codesign --verify --deep --strict.
- Verified install output: installed /Applications/Freefall.app signed by Developer ID Application: David Carlton (BG856GB4D8), Timestamp=Dec 21, 2026 at 11:15:06, shasum byte-identical to build.
- Set Developer ID as default signing identity by adding export FREEFALL_SIGN_ID="Developer ID Application: David Carlton (BG856GB4D8)" to ~/.zshrc.local, sourced last by ~/.startup/zsh/init.zsh.
- LaunchServices now lists exactly one path (/Applications/Freefall.app); dev copy is unregistered to prevent accidental launch.

## Concepts
- make install
- Developer ID code signing
- codesign --verify --deep --strict
- TCC
- LaunchServices
- build automation

## Files
- `/Applications/Freefall.app`
- `~/Work/freefall/app/build/Freefall.app`
- `~/.zshrc.local`
- `~/.startup/zsh/init.zsh`

_Importance: 5 · Confidence: 1_
