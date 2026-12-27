---
type: CommandRun
title: Verified gateway rail slot refs removed from dist bundles
description: Ran grep checks on Hermes desktop app dist bundle and extracted asar
resource: agentmemory://observation/obs_mtd6qn3l_477c1cca3c71
tags: ["profile-rail-rest-square", "profile-rail-gateway", "asar bundle extraction", "gateway rail code removal verification", "commandrun"]
timestamp: 2026-08-28T16:47:58.831179+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

Verified that the 'profile-rail-rest-square' slot references were removed (count 0) from both the local dist bundle and the freshly extracted asar bundle, while 'profile-rail-gateway' remains present once in each. This confirms the at-rest gateway rail code removal took effect in the built artifacts.

## Facts
- Working directory: $HOME/.hermes/hermes-agent/apps/desktop
- ASAR path: release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- dist bundle: 0 'profile-rail-rest-square' refs, 1 'profile-rail-gateway' ref
- asar bundle (extracted to /tmp/asar-v3): 0 'profile-rail-rest-square' refs, 1 'profile-rail-gateway' ref
- Found asar asset files: agents-DJR3LBH9.js and index-j0kBwE-M.js
- Exit code: 0, command auto-approved after delete-in-root-path flag

## Concepts
- profile-rail-rest-square
- profile-rail-gateway
- asar bundle extraction
- gateway rail code removal verification

## Files
- `$HOME/.hermes/hermes-agent/apps/desktop/dist/assets/index-*.js`
- `$HOME/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/tmp/asar-v3/dist/assets/index-j0kBwE-M.js`

_Importance: 5 · Confidence: 1_
