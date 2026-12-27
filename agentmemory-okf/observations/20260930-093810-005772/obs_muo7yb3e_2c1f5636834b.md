---
type: Search
title: Found profile ordering atom and sort function in profile.ts
description: Search for export function sortByProfileOrder and export const $profileOrder
resource: agentmemory://observation/obs_muo7yb3e_2c1f5636834b
tags: ["Zustand atom", "profile ordering", "sortProfilesByOrder", "search"]
timestamp: 2026-09-30T14:47:06.407111+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A search for profile ordering exports found $profileOrder Zustand atom backed by localStorage key hermes.desktop.profileOrder, plus sortByProfileOrder generic helper that delegates to sortProfilesByOrder using item.name. New profiles sort to the end until manually reordered.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts
- Line 200: PROFILE_ORDER_STORAGE_KEY = 'hermes.desktop.profileOrder'
- Line 202: export const $profileOrder = atom<string[]>(storedStringArray(PROFILE_ORDER_STORAGE_KEY))
- Line 204: subscribes to persist order via persistStringArray(PROFILE_ORDER_STORAGE_KEY, [...value])
- Lines 213-215: export function sortByProfileOrder<T extends { name: string }>(items: T[], order: string[]): T[] delegates to sortProfilesByOrder(items, order, item => item.name)
- Comment: freshly created profile lands at end until user drags it; unordered names alphabetise at tail

## Concepts
- Zustand atom
- profile ordering
- sortProfilesByOrder

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`

_Importance: 5 · Confidence: 1_
