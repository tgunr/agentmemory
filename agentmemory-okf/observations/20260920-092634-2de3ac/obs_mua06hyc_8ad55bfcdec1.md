---
type: CommandRun
title: Listed macOS plug-ins and extensions via pluginkit -m
description: Terminal inspection of registered macOS extension bundles
resource: agentmemory://observation/obs_mua06hyc_8ad55bfcdec1
tags: ["pluginkit", "macOS plug-in registry", "macOS app extensions", "QuickLook extensions", "Share Extensions", "App Intents", "commandrun"]
timestamp: 2026-09-20T16:00:45.154228+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 2
confidence: 1
---
# Summary

The terminal command queried the macOS plug-in registry and returned a truncated inventory of bundle identifiers and versions. It mixes Apple system extensions with third-party share, QuickLook, shortcut, and App Intent extensions, providing a snapshot of installed plug-ins without showing the full registry.

## Facts
- Ran pluginkit -m piped through head -30 and received exit code 0 with no error.
- Output is a truncated list of macOS plug-in/extension bundle identifiers with version numbers, not a complete registry.
- Third-party entries include at.EternalStorms.Yoink-setapp.YoinkWebURLShareExtension 3.7.6, com.getcleanshot.app-setapp.AnnotateShareExtension 5.0, org.sbarex.SourceCodeSyntaxHighlight.ShortcutCommand 2.1.27, org.sbarex.QLMarkdown.QLExtension 1.0.23, app.diagrams.DiagramsMac-setapp.QuickLookThumbnailExtension 2.3.9, com.tid.Alignment-for-Xcode.Alignment 1.2.0, me.charlick.prismbooks.intents 2026.4.24, and uk.co.tla-systems.pcalc.PCalc-Intents-Extension 4.11.5.
- Some entries have leading plus or minus markers, such as + com.apple.share.AirDrop.send 27.0, + com.apple.share.Mail.compose 871, and - com.apple.share.Messages.window 871; the observation does not define those markers.
- The list also contains Apple system extensions for Areas such as TransparencyUI, Shortcuts, QuickLook, Siri, Home, Mail, Messages, and Photos.

## Concepts
- pluginkit
- macOS plug-in registry
- macOS app extensions
- QuickLook extensions
- Share Extensions
- App Intents

_Importance: 2 · Confidence: 1_
