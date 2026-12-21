---
type: CommandRun
title: Committed BoxCodesView tap hijacking fix
description: iOS/Mac Codes sheet commit after staging BoxCodesView.swift and BoxDetailView.swift
resource: agentmemory://observation/obs_mvb70s3r_0d99f33bfbb7
tags: ["SwiftUI", "buttonStyle .borderless", "tap propagation", "CoreButton", "AirPrint print dialog", "CodePrinter.printImage", "ImagePickerPresenter", "ShareLink", "commandrun"]
timestamp: 2026-10-16T16:39:44.196Z
source: agentmemory
session_id: ses_ec0bd4093ffeTDL2iQb5UT0ZWB
importance: 6
confidence: 1
---
# Summary

A git commit was created to fix Codes sheet row taps opening AirPrint instead of their intended actions. The change stages two Swift files and adds a borderless button style to isolate taps, followed by build and simulator verification.

## Facts
- Committed in /Users/davec/Desktop/BoxTap with a message fixing BoxCodesView print button hijacking row taps.
- Staged BoxTap/BoxTap/BoxCodesView.swift and BoxTap/BoxTap/BoxDetailView.swift before committing.
- Root cause: rows were inside a default CoreButton and tap propagated to the Print button behind the sheet, swallowing Share, Save, and Add actions.
- Fix: added .buttonStyle(.borderless) behind the code-form VStack so each button handles only its own action.
- Handlers: Print uses CodePrinter.printImage; Save to box uses Deletion.request and AddBoxView; Share uses ShareLink; Save to Photos uses ImagePickerPresenter.
- Release build succeeds for iOS and Mac Designed for iPad; iOS 17 simulator verified only Print opens the print dialog while other actions run their handlers.

## Concepts
- SwiftUI
- buttonStyle .borderless
- tap propagation
- CoreButton
- AirPrint print dialog
- CodePrinter.printImage
- ImagePickerPresenter
- ShareLink
- AddBoxView
- Deletion.request
- iOS Mac build
- iOS 17 simulator

## Files
- `/Users/davec/Desktop/BoxTap/BoxTap/BoxCodesView.swift`
- `/Users/davec/Desktop/BoxTap/BoxTap/BoxDetailView.swift`

_Importance: 6 · Confidence: 1_
