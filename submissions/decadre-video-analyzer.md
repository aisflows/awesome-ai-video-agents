---
slug: decadre-video-analyzer
name: Analyze reference videos into Image/Video/Audio AI prompts, LUTs & MCP
summary: Sends a reference video (<=210s) to DeCadre Remote MCP and returns Image/Video/Audio AI prompts, BXX_AI_BLOCK.zip, Ref Swap (Pro), LUT, LUFS/BPM & CapCut/Resolve/Premiere/Blender timelines.
description: >
  Connects coding and creative agents to the hosted DeCadre Remote HTTP MCP server
  (https://aisflows.com/api/decadre/mcp) with zero local Python or FFmpeg setup —
  an AI video reference analyzer ("iZotope Ozone for finished video").
  Pipeline: prepare_upload or public HTTPS URL -> cost-gated start_analysis -> wait_for_analysis ->
  read_analysis_artifact. Outputs model-ready AI prompts across 11 languages (Nano Banana / Seedream,
  Midjourney, Seedance, Kling, Wan, Suno, Seed Audio 1.5, ElevenLabs), Ref Swap (Pro),
  BXX_AI_BLOCK.zip, timed storyboard frames, Rec.709 33x33x33 .cube 3D LUT, canonical 5-color
  palette, LUFS/BPM beat grid, clean SRT, and ready timelines (CapCut, HyperFrames, Remotion TSX,
  FFmpeg, DaVinci Resolve, Premiere XML, Final Cut Pro, Blender 3D previs). Not for rendering or
  generating new footage from scratch (pair with a generation or rendering workflow afterward).
type: skill
shelf: model
category: research
tags: [video-analysis, video-to-prompt, ai-prompts, ai-video, prompt-engineering, storyboard, mcp, seedance, kling, midjourney, suno, elevenlabs]
publisher: AIS FLOWS
source:
  url: https://github.com/aisflows/decadre-mcp-skill
  license: MIT
install:
  claude-code: npx skills add aisflows/decadre-mcp-skill --skill decadre-video-analyzer -a claude-code
  codex: npx skills add aisflows/decadre-mcp-skill --skill decadre-video-analyzer -a codex
  cursor: npx skills add aisflows/decadre-mcp-skill --skill decadre-video-analyzer -a cursor
  gemini-cli: npx skills add aisflows/decadre-mcp-skill --skill decadre-video-analyzer -a gemini-cli
agents: [claude-code, codex, cursor, gemini-cli]
requires: ["DECADRE_MCP_TOKEN (Studio $49 lifetime unlock at https://aisflows.com/decadre/; discovery is public and free)"]
cost: "Discovery ($0, no key). Standard analysis = 1 credit, Pro = 2 credits (one-time packs $3-$49; 1 free Standard web run without card; auto-refund on failure or >210s)."
useWhen:
  - A short reference ad, trailer, or reel (<=210s) must be analyzed into Image/Video/Audio AI prompts, BXX_AI_BLOCK.zip, timed storyboards, a .cube LUT, LUFS/BPM beat grid, and optional editor/code/3D exports
notFor:
  - Generating new AI video clips from a blank text prompt (use a text-to-video skill)
  - Offline local-only forensic classification without a remote service (use rea-video)
example:
  url: https://github.com/aisflows/decadre-showcase/blob/main/assets/01-decadre-overview-live-1920x1080.png
  credit: AIS FLOWS
  note: Real live DeCadre UI showing Image/Video/Audio AI prompts, timed storyboard frames, Rec.709 33x33x33 .cube LUT, LUFS/BPM beat grid, and optional exports (Geely EX2 commercial, Pro Deep).
---

Reviewer notes:
- Verified Remote HTTP MCP endpoint (`https://aisflows.com/api/decadre/mcp`): public discovery (`initialize`, `tools/list`, `prompts/list`, `resources/list`, `resources/templates/list`, `ping`) returns HTTP 200 without auth; `tools/call` requires Bearer auth (HTTP 401 without token).
- Listed on Official MCP Registry (`io.github.aisflows/decadre@1.0.1`) and Glama (`Ownership verified`, `Healthy`, `TDQS A 4.0/5`).
- Zero bundled media files inside `aisflows/decadre-mcp-skill`; real CC0 *Sintel HD* output packs live separately in `https://github.com/aisflows/decadre-showcase`.
- Full disclosure: submitted by the founder of AIS FLOWS / DeCadre.
