---
type: CommandRun
title: scripts/install.sh modified to use external DerivedData and updated UTI verification
description: Ran git diff on scripts/install.sh; command timed out before listing DXF Files directory contents
resource: agentmemory://observation/obs_mw9pnaeh_a63e44debf31
tags: ["Xcode DerivedData build path", "codesign FinderInfo xattr resource fork", "Quick Look UTI com.atomicgeese.dxf", "pluginkit PluginKit extension registration", "shell install script", "commandrun"]
timestamp: 2026-11-09T20:25:17.412146+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 7
confidence: 1
---
# Summary

The terminal command ran git diff on scripts/install.sh and timed out before completing the directory listings. The diff shows the install script was changed to redirect Xcode DerivedData out of the repo (to ~/Library/Developer/Xcode/DerivedData/DXFQuickLook) to avoid FinderInfo/xattrs from Google Drive Desktop that break codesign. It also unregisters the staging copy from LaunchServices, updated verification guidance for macOS 26+ (qlmanage hangs, use pluginkit/Finder instead), and documented UTI conflicts with MakerLook's com.atomicgeese.dxf claim.

## Facts
- Command timed out after 180s with exit code 124; only the git diff portion completed
- scripts/install.sh added DERIVED_DATA variable defaulting to $HOME/Library/Developer/Xcode/DerivedData/DXFQuickLook
- xcodebuild -derivedDataPath changed from "build" to "$DERIVED_DATA" to keep build products out of the repo
- Reason: build products under ~/Desktop get stamped with FinderInfo/fileprovider xattrs (Google Drive Desktop backup), causing codesign to fail with "resource fork, Finder information, or similar detritus not allowed"
- BUILT path updated from build/Build/Products/... to $DERIVED_DATA/Build/Products/...
- Added lsregister -u on the staging copy ($BUILT) so PluginKit only claims the installed copy, not the build-product one
- Verify instructions updated: qlmanage -t/-p hangs on macOS 26+ for sandboxed QL extensions; use pluginkit and Finder Space bar instead
- .dxf files resolve to com.atomicgeese.dxf (MakerLook's active UTI claim); DXF extensions declare that UTI too
- MakerLook QL extensions can be set aside with: pluginkit -e ignore -i com.atomicgeese.makerlook.Preview and -i com.atomicgeese.makerlook.Thumbnail
- Commands ls -la "DXF Files/", du -sh, and ls -la | grep -c did not execute due to timeout

## Concepts
- Xcode DerivedData build path
- codesign FinderInfo xattr resource fork
- Quick Look UTI com.atomicgeese.dxf
- pluginkit PluginKit extension registration
- shell install script

## Files
- `scripts/install.sh`

_Importance: 7 · Confidence: 1_
