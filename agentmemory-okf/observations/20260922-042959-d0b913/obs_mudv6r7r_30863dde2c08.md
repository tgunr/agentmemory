---
type: CommandRun
title: macOS code signing identities discovered via security find-identity
description: Terminal command listing available codesigning identities on the host
resource: agentmemory://observation/obs_mudv6r7r_30863dde2c08
tags: ["macOS code signing identities", "security find-identity", "codesigning", "commandrun"]
timestamp: 2026-09-23T08:52:03.780005+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A terminal command queried the macOS keychain for valid code signing identities and returned two: a Developer ID Application identity and an Apple Development identity, both belonging to David Carlton. This reveals which signing certificates are available on the machine for building and distributing macOS/iOS applications.

## Facts
- Command: security find-identity -v -p codesigning
- Two valid identities found
- Identity 1: 719BE53BF56BDE02ED04931890D75CF74E9E9E12 "Developer ID Application: David Carlton (BG856GB4D8)"
- Identity 2: B44C9C4DAB40663C19DF5BE0313B2F8178F415E6 "Apple Development: David Carlton (D8BD4M78SW)"
- Exit code: 0

## Concepts
- macOS code signing identities
- security find-identity
- codesigning

_Importance: 5 · Confidence: 1_
