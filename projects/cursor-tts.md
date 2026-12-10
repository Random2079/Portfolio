# Cursor TTS

[Русская версия](cursor-tts.ru.md) · [Home](../README.md)

**Repository:** [`Cursor-TTS`](https://github.com/Random2079/Cursor-TTS) · Public — source and setup  
**Stack:** Python, PyQt, AutoHotkey, local and online TTS engines  
**Status:** Public personal project.

## Problem

Long coding-agent answers and other text are inconvenient to read while continuing work. Switching attention to large blocks slows the loop.

## Solution

A Windows **text-to-speech utility**: desktop panel and/or CLI talk to a background daemon with a playback queue. Optional Cursor integration can speak agent replies; the same stack works for ordinary text without Cursor.

## Architecture

```mermaid
flowchart LR
  inputs[CLI / panel / optional editor hook] --> daemon[Background daemon]
  daemon --> queue[Playback queue]
  queue --> engine[Selected speech engine]
```

## Main capabilities

- Standalone speech for files and selections without requiring Cursor  
- Optional auto-speak path for Cursor Agent replies  
- Multiple engines (local and online), pause/resume, queue clear, warmup  
- Text preprocessing, pronunciation handling and language segmentation  
- Public repository with setup instructions  

## Personal contribution

| Area | Role |
| --- | --- |
| Direction & requirements | Dual mode: general TTS vs optional Cursor Agent path |
| Architecture | Client/daemon split and playback queue |
| Acceptance | Verified panel/CLI behaviour and demo recording |
| Defect finding | Queue control, engines and text prep during acceptance |

## Demonstration

[![Cursor TTS demo](../demos/cursor-tts-demo.gif)](https://github.com/Random2079/Cursor-TTS/blob/main/docs/demo_151324.mp4)

- Full video (~24 s): [demo_151324.mp4](https://github.com/Random2079/Cursor-TTS/blob/main/docs/demo_151324.mp4)  
- [Setup and documentation](https://github.com/Random2079/Cursor-TTS#readme)  
- Index: [demos/](../demos/README.md)

## Notes

Public reference project for the portfolio: clone, setup and demo are available without private access.
