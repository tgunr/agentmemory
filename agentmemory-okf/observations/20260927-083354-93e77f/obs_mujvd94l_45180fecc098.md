---
type: CommandRun
title: Inspected Affinity SDK Application and Document static APIs
description: Explored static getters, async helpers, and document enumeration methods
resource: agentmemory://observation/obs_mujvd94l_45180fecc098
tags: ["Affinity SDK", "JavaScript static API", "document enumeration", "lazy initialization", "async helpers", "commandrun"]
timestamp: 2026-09-27T13:43:43.986285+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Inspected the Affinity SDK's Application and Document JavaScript APIs to understand available static helpers, metadata getters, current-document access, and document enumeration behavior. The results confirm Application.documents is the collection access point while Document.current and Document.enumerateAll handle active open documents.

## Facts
- Application static methods include confirmAsync, promptAsync, and chooseFileAsync.
- Application static getters include compileDate, platformName, shortVersion, version, buildVersion, majorVersion, minorVersion, revisionVersion, documentVersion, buildKind, productCopyrightMessage, productFullName, productLongName, productPrimaryFileExtension, productVersionName, productShortName, and suiteFullName.
- Application has a static documents getter at application.js:97; no matching get documents declaration was found in document.js.
- Document history is lazily initialized via DocumentHistory.create(this).
- Document.current calls DocumentApi.getCurrent(), verifies DocumentApi.isOpen(), and returns a new Document or null.
- Document.enumerateAll(callback) wraps each documentHandle in new Document and delegates to DocumentApi.enumerateOpen.

## Concepts
- Affinity SDK
- JavaScript static API
- document enumeration
- lazy initialization
- async helpers

## Files
- `/tmp/affinity-sdk/application.js`
- `/tmp/affinity-sdk/document.js`

_Importance: 3 · Confidence: 1_
