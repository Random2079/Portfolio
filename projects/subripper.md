# SubRipper

[Русская версия](subripper.ru.md) · [Home](../README.md)

**Repository:** [`YouTube_Translator`](https://github.com/Random2079/YouTube_Translator) · Private — access required  
**Product UI:** **Tide** (default shell); legacy **Slate** remains available  
**Stack:** Python, PySide6, QtWebEngine, yt-dlp; optional speech recognition and LLM analysis  
**Status:** Personal working pet project. Tide is the primary interface; some playback and packaging details continue to be verified in acceptance.

## Problem

Reviewing video content is slower without searchable text and timestamps. Manual transcription for every review does not scale. A desktop shell also needs a comfortable media environment for longer sessions.

## Solution

**SubRipper** turns a video URL into local text artifacts and a Tide desktop workflow: retrieve subtitles, normalise plain and timestamped outputs, play media, run optional AI analysis after text exists — plus **video wallpaper**, a **music library** and an edge **mini-player**.

## Architecture

```mermaid
flowchart LR
  url[Video URL] --> fetch[Subtitle retrieval]
  fetch --> norm[Normalise and split outputs]
  norm --> plain[Plain-text buffer]
  norm --> timed[Timestamped transcript]
  plain --> tide[Tide UI]
  timed --> tide
  timed --> ai[Optional AI analysis]
  library[Music library] --> tide
  tide --> wallpaper[Video wallpaper]
  tide --> mini[Edge mini-player]
```

## Main capabilities

**Subtitles and review**
- Subtitle retrieval via yt-dlp when tracks are available  
- Plain-text buffer for reading/copying and timestamped transcript for seeking/citation  
- Optional speech recognition when subtitles are missing; optional LLM analysis after text is ready  

**Tide shell**
- Default Tide UI (Slate remains as compact fallback)  
- Embedded player and local media workflow  
- **Video wallpaper** — media can continue on the desktop background while the main window is hidden or reduced  
- **Music library** — catalog with search/sort and queue  
- **Mini-player** — compact edge panel for transport and catalog without keeping the full window open  

## Personal contribution

| Area | Role |
| --- | --- |
| Direction & requirements | SubRipper product name, Tide-as-default UX, subtitle-first review loop |
| Architecture | Split retrieval / text shaping / UI; wallpaper + library + mini-player around one media session |
| Acceptance | Manual acceptance of Tide flows (player, settings, mini-player, shell defaults) |
| Defect finding | Playback, navigation and UI defects during acceptance |

## Demonstration

[![SubRipper preview](../demos/subripper-preview.gif)](../demos/subripper-demo-clean.mp4)

Primary walkthrough: [subripper-demo-clean.mp4](../demos/subripper-demo-clean.mp4) (~11 s) — library playback and subtitle extract UI; Sign In / failed-player segment removed.  
Original full recording kept: [subripper-demo.mp4](../demos/subripper-demo.mp4) (~54 s).

**Auto density / wallpaper transparency** (separate clip):

[![SubRipper auto density](../demos/subripper-auto-density.gif)](../demos/subripper-auto-density.mp4)

Companion MP4: [subripper-auto-density.mp4](../demos/subripper-auto-density.mp4) (~7 s)

**Mini-player:** described in capabilities above; no privacy-safe source recording found for a dedicated GIF — not simulated.  
Index: [demos/](../demos/README.md)

## Notes

Private source, API keys, browser profiles and downloaded media libraries are not published in this showcase.
