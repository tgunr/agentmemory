---
type: CommandRun
title: Verify codesign of MakerLook Preview and Thumbnail app extensions
description: codesign -dvvv on both appex bundles succeeded (exit 0)
resource: agentmemory://observation/obs_muh4ehlm_b800a0c9edc7
tags: ["codesign", "code signing verification", "Quick Look app extension", "appex bundle", "hardened runtime", "Mach-O universal binary", "TestFlight distribution", "entitlements/CDHash", "commandrun"]
timestamp: 2026-09-25T15:33:19.640266+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

Verified that both the MakerLookQuickLook preview and thumbnail app extensions are correctly signed and embedded in the installed MakerLook.app. Both use hardened runtime and a TestFlight Beta Distribution certificate under team 2NF7226F45, confirming a valid TestFlight-distributed build with universal x86_64/arm64 slices.

## Facts
- MakerLookPreview.appex executable: /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview
- Preview identifier: com.atomicgeese.makerlook.Preview
- MakerLookThumbnail.appex executable: /Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/MacOS/MakerLookThumbnail
- Thumbnail identifier: com.atomicgeese.makerlook.Thumbnail
- Both are bundle with Mach-O universal (x86_64 arm64)
- Both have CodeDirectory v=20500 with flags=0x10000(runtime) (hardened runtime enabled)
- Both signed with Authority chain: TestFlight Beta Distribution → Apple Worldwide Developer Relations Certification Authority → Apple Root CA
- TeamIdentifier=2NF7226F45 for both; Runtime Version=27.0.0
- Preview CDHash sha256 ee13ef0a09dc7d2c522aa5aeef20f0e69f891506, Signature size 4757, 22 Info.plist entries, Sealed Resources version=2 rules=13 files=2
- Thumbnail CDHash sha256 261cc9a5a7d0923d2e2b87c2484dce2411dac76b, Signature size 4757, 22 Info.plist entries, Sealed Resources version=2 rules=13 files=2
- Total signatures=1, Chosen signature=1, Internal requirements count=1 size=116 for each

## Concepts
- codesign
- code signing verification
- Quick Look app extension
- appex bundle
- hardened runtime
- Mach-O universal binary
- TestFlight distribution
- entitlements/CDHash

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/MacOS/MakerLookThumbnail`

_Importance: 3 · Confidence: 1_
