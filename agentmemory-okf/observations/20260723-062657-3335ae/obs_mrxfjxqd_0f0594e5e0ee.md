---
type: Search
title: Search for profile pulse animations
description: Locating CSS keyframes and component usage for profile status indicators
resource: agentmemory://observation/obs_mrxfjxqd_0f0594e5e0ee
tags: ["CSS keyframes", "conditional class application", "prefers-reduced-motion", "profile pulse animation", "search"]
timestamp: 2026-07-23T11:30:41.408899+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 4
confidence: 1
---
# Summary

The search identified the CSS implementation of profile pulse animations and their application within the profile-switcher component. This confirms how visual feedback for profile completion and attention is managed via CSS classes and React state.

## Facts
- Found 46 matches for "profile-finished-pulse" and "profile-attention-pulse"
- CSS definitions for @keyframes and classes exist in styles.css
- profile-switcher.tsx uses these classes conditionally based on pulseFinished and pulseAttention states
- Animations include support for prefers-reduced-motion

## Concepts
- CSS keyframes
- conditional class application
- prefers-reduced-motion
- profile pulse animation

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/styles.css`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 4 · Confidence: 1_
