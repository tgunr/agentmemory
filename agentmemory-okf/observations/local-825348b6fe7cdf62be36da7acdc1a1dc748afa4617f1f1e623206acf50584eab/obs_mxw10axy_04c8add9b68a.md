---
type: FileRead
title: Read OnboardingManualProvidersTests.swift
description: Regression tests for manual onboarding key providers (#759)
resource: agentmemory://observation/obs_mxw10axy_04c8add9b68a
tags: ["Swift Testing framework", "Regression test", "Onboarding manual providers", "BrainLaunch providers", "fileread"]
timestamp: 2026-12-20T15:53:58.630083+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

Read a Swift test file containing regression tests for issue #759, where DeepSeek was missing from the onboarding's Configure manually list. The tests verify that every key provider can be configured manually, that DeepSeek is offered, and that every manual choice maps to a known BrainLaunch provider.

## Facts
- File path: /Users/davec/Work/freefall/app/Tests/FreefallAppTests/OnboardingManualProvidersTests.swift
- File size: 1054 bytes, 28 lines total
- Tests DeepSeek was missing from Configure manually list regression (#759)
- Three test functions: everyKeyProviderCanBeConfiguredManuallyInOnboarding, configureManuallyOffersDeepSeek, everyManualChoiceIsAKnownProvider
- Uses @MainActor and @Test from Swift Testing framework
- Tests that all BrainLaunch providers with keyAccount appear in OnboardingView.manualProviders

## Concepts
- Swift Testing framework
- Regression test
- Onboarding manual providers
- BrainLaunch providers

## Files
- `/Users/davec/Work/freefall/app/Tests/FreefallAppTests/OnboardingManualProvidersTests.swift`

_Importance: 2 · Confidence: 1_
