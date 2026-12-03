# Projects & resources

Each project has its own development repository. The public Cursor TTS repository is linked below. Private source repositories require separate access.

## Portfolio News

**Repository:** `Portfolio_News_App` · Private — access required

**Problem:** Checking financial news across multiple sources and matching it to instruments takes time. The tool reduces repeated manual checks by collecting, storing and exposing filtered items through a local API.

**Architecture:** News sources → collection and filtering → SQLite → FastAPI → React dashboard.

**Engineering highlights**
- Relational mapping between news items and instruments.
- Source polling, filtering, coverage and diagnostic endpoints.
- Separate API and UI layers, with an existing lightweight UI as a fallback.
- Poll jobs can be started and cancelled through the API while status remains queryable.

**Confirmed API endpoints**
- `GET /api/news` — list stored news items
- `GET /api/tickers` — list tracked instruments
- `GET /api/coverage` — coverage diagnostics for sources / instruments
- `GET /api/poll/status` — current poll job status
- `POST /api/poll` — start a poll run
- `POST /api/poll/cancel` — cancel an in-progress poll

**Synthetic sample** (`GET /api/news` item shape; illustrative only, not live data):

```json
{
  "id": 101,
  "ticker_id": "DEMO",
  "title": "Example issuer publishes quarterly update",
  "url": "https://example.com/news/101",
  "source": "example-wire",
  "published_at": "2026-03-15T09:30:00+00:00",
  "created_at": "2026-03-15T09:31:12+00:00",
  "notified": 0
}
```

**Stack:** Python, FastAPI, SQLite, React.

**Status:** Personal, local prototype. Development repository is private. Not an investment advisory or production financial service.

## Agent Bridge

**Repository:** `ChatGPT_Cursor_Bridge` · Private — access required

**Problem:** Manually moving prompts and results between a browser chat and coding agents interrupts other work. The bridge keeps capture, execution and delivery in one local workflow.

**Architecture**

```text
Browser extension
        │
        ▼
Local Python bridge  ──►  task queue / state store
        │
        ▼
Coding-agent CLI (executor session)
        │
        ▼
Result delivery back to the chat / UI
```

```mermaid
flowchart LR
  ext[Browser extension] --> bridge[Local Python bridge]
  bridge --> queue[Task queue and state]
  queue --> cli[Coding-agent CLI]
  cli --> bridge
  bridge --> delivery[Result delivery]
```

**Task lifecycle**

| Stage | What happens |
| --- | --- |
| Capture | Extension sends a command into the local bridge |
| Queue | Bridge records the task, applies duplicate protection and routes it |
| Running | An executor session runs the coding-agent CLI |
| Deliver | Bridge records a delivery receipt when delivery can be confirmed |
| Cancel / stop | Explicit stop controls can end work in progress |
| Uncertain result | Failed or unclear outcomes are not blindly retried |

**Engineering highlights**
- Separates command capture, routing, execution and return delivery.
- Tracks task lifecycle and executor sessions.
- Uses duplicate protection, explicit stop controls and delivery acknowledgements; uncertain results are not blindly retried.
- Supports background operation without relying on global keyboard shortcuts for the extension delivery path.

**Stack:** Python, React, Chrome extension, native messaging, CLI integrations.

**Status:** Personal tool under active development. Core routing and lifecycle handling are in place; background delivery and some routing edge cases are still being refined. Development repository is private.

## Cursor TTS

**Repository:** [`Cursor-TTS`](https://github.com/Random2079/Cursor-TTS) · Public — source code and setup instructions

**Problem:** Long coding-agent responses and other text can be inconvenient to read while working.

**Architecture:** CLI / desktop panel / optional editor hook → background daemon → playback queue → selected speech engine.

**Engineering highlights**
- Standalone Windows text-to-speech utility with optional Cursor integration.
- Multiple local and online speech engines, pause/resume, queue clearing and warmup.
- Text preprocessing, pronunciation handling and language segmentation.
- Unit tests cover playback behaviour and text preparation.

**Stack:** Python, PyQt, AutoHotkey, TTS integrations.

**Status:** Public personal project.

**Resources**
- [Setup and documentation](https://github.com/Random2079/Cursor-TTS#readme)
- [Video demo (24 seconds)](https://github.com/Random2079/Cursor-TTS/blob/main/docs/demo_151324.mp4)
- [Playback tests](https://github.com/Random2079/Cursor-TTS/blob/main/test_tts_playback.py)
- [Text processing tests](https://github.com/Random2079/Cursor-TTS/blob/main/test_text_prep.py)

## SubRipper

**Repository:** `YouTube_Translator` · Private — access required

**Problem:** Reviewing video content is easier with searchable text and timestamps. The tool turns a video URL into local text artifacts that can be scanned, quoted and optionally analysed further.

**Architecture:** Video URL → subtitle retrieval → normalisation and split outputs → local player and optional AI analysis.

**Subtitle and text processing**
- Retrieves available subtitles for a given video URL (via yt-dlp) instead of relying on manual transcription for every review.
- Normalises subtitle cues into two local text products: a plain-text buffer for fast reading/copying, and a timestamped transcript for seeking and citation.
- Keeps retrieval, text shaping and playback concerns separable so subtitle processing can be reused without the UI.
- Optional speech recognition can fill gaps when subtitles are missing; optional language-model steps are for analysis after text exists, not for the core extraction path.

**Engineering highlights**
- Subtitle extraction and processing with separate plain-text and timestamped output.
- Embedded player and local media workflow.
- Optional speech recognition and language-model integration behind the core text pipeline.

**Stack:** Python, PySide6, QtWebEngine, yt-dlp, optional Whisper and LLM integrations.

**Status:** Personal project under development. Core subtitle-to-text flow is the main deliverable; recent playback changes are still being verified. Development repository is private.
