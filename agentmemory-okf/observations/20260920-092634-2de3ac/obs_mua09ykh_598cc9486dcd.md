---
type: CommandRun
title: QLMarkdown Quick Look extension Info.plist dumped
description: Reference comparison to rule out Quick Look being broken
resource: agentmemory://observation/obs_mua09ykh_598cc9486dcd
tags: ["Quick Look extension", "Info.plist", "QLMarkdown", "Uniform Type Identifiers (UTI)", "commandrun"]
timestamp: 2026-09-20T16:03:26.654397+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

A terminal command used plutil to print the full Info.plist of the QLMarkdown Quick Look extension located at /Applications/QLMarkdown.app/.../Markdown QL Extension.appex/Contents/Info.plist. The output confirms the extension is properly configured as a data-based Quick Look preview for multiple markdown UTIs, serving as a working reference during troubleshooting.

## Facts
- Bundle identifier: org.sbarex.QLMarkdown.QLExtension
- Display name: QLMarkdown Preview Extension
- Executable: Markdown QL Extension; package type: XPC!
- Version 1.0.23, build 49; built with Xcode 16E140 against macOS 15.4 SDK
- Extension point: com.apple.quicklook.preview; principal class: Markdown_QL_Extension.PreviewViewController
- QLIsDataBasedPreview is true; QLSupportsSearchableItems is false
- Supported content types include public.markdown, net.daringfireball.markdown, com.rstudio.rmarkdown, net.ia.markdown, org.textbundle.package, org.quarto.qmarkdown, and several dyn. UTIs
- Minimum system version: 11.0; copyright SBAREX 2020-2025
- Command exited with code 0; no error

## Concepts
- Quick Look extension
- Info.plist
- QLMarkdown
- Uniform Type Identifiers (UTI)

## Files
- `/Applications/QLMarkdown.app/Contents/PlugIns/Markdown QL Extension.appex/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
