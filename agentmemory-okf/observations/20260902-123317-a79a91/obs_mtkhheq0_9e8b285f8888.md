---
type: discovery
title: Loaded media-tools skill for media generation and processing
description: Skill view returned media-tools metadata and linked reference documentation
resource: agentmemory://observation/obs_mtkhheq0_9e8b285f8888
tags: ["media generation", "GIF search", "Suno/HeartMuLa music generation", "Manim animations", "p5.js generative art", "audio spectrograms and MFCC features", "YouTube transcript extraction", "ASCII art and ASCII video", "discovery"]
timestamp: 2026-09-02T19:23:07.075851+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 2
confidence: 1
---
# Summary

The agent loaded the media-tools skill to discover available media-generation and processing workflows. It provides a task-to-reference decision guide covering GIFs, music, animations, generative art, audio analysis, YouTube transcripts, and ASCII media. This helps select the appropriate tool without assuming unsupported capabilities.

## Facts
- The media-tools skill is version 1.0.0, authored by Hermes Agent, licensed MIT, with tags media, GIF, music, animation, p5js, YouTube, ASCII, and audio.
- Its description covers GIF search, music generation via Suno/HeartMuLa, Manim animations, p5.js generative art, audio visualization, YouTube transcripts, and ASCII art/video.
- GIF search uses Tenor through curl and jq; music generation includes HeartMuLa and AudioCraft/MusicGen via the mlops audiocraft-audio-generation skill.
- Manim CE animations are described in a 3Blue1Brown style for math, algorithms, and educational visualization.
- p5.js supports generative art, shaders, interactive pieces, and 3D scenes; Songsee generates spectrograms and features including mel, chroma, and MFCC.
- YouTube content extraction supports transcripts converted to summaries, threads, blog posts, and other formats.
- ASCII tooling includes pyfiglet, cowsay, boxes, and image-to-ASCII conversion; ASCII video converts video/audio to colored ASCII MP4/GIF.
- The decision guide maps GIF embedding to gif-search, song generation to songwriting-and-ai-music and heartmula, math animation to manim-video, generative art to p5js, audio frequency analysis to songsee, YouTube text conversion to youtube-content, ASCII text/image to ascii-art, and ASCII video to ascii-video.
- The skill is available with no required environment variables, commands, credentials, or setup; linked references include gif-search, heartmula, p5js, songsee, youtube-content, manim, ascii-video, songwriting-and-ai-music, and ascii-art.

## Concepts
- media generation
- GIF search
- Suno/HeartMuLa music generation
- Manim animations
- p5.js generative art
- audio spectrograms and MFCC features
- YouTube transcript extraction
- ASCII art and ASCII video
- skill reference docs

## Files
- `/Users/davec/.hermes/skills/media/media-tools/SKILL.md`

_Importance: 2 · Confidence: 1_
