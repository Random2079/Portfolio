# Python Backend & Automation

I build Python backends, data pipelines, and integrations for repetitive work. I’m open to small freelance projects and junior backend roles.

[Cursor TTS demo](#cursor-tts) · [More projects](#more-projects) · [Technical notes](docs/projects.md) · [Contact](#contact)

## Cursor TTS

A Windows text-to-speech utility for coding-agent responses and selected text. A Python daemon handles the playback queue, text preparation, and speech-engine selection. The PyQt panel exposes playback controls.

![Cursor TTS panel during playback, with the timer and progress bar changing](docs/media/cursor-tts-demo.gif)

*Silent preview of the playback controls.* [Original MP4 with sound (24 seconds)](https://github.com/Random2079/Cursor-TTS/blob/main/docs/demo_151324.mp4)

[Source and setup](https://github.com/Random2079/Cursor-TTS#readme) · [Architecture and tests](docs/projects.md#cursor-tts)

## More projects

### Portfolio News

A local news pipeline that collects articles, links them to instruments, and serves filtered records through a FastAPI API backed by SQLite. [API, architecture, and synthetic example](docs/projects.md#portfolio-news)

### Agent Bridge

A Chrome extension and local Python service that route ChatGPT tasks to coding agents. The bridge tracks execution, cancellation, duplicate prevention, and delivery receipts. [Architecture and task lifecycle](docs/projects.md#agent-bridge)

### SubRipper

A PySide6 tool that turns available video subtitles into searchable text and timestamped transcripts. [Subtitle workflow and architecture](docs/projects.md#subripper)

Detailed notes are available for all four projects. Cursor TTS is the public source repository.

## Contact

For a project, share the input, expected output, and any constraints. [GitHub profile](https://github.com/Random2079) · [Open an issue](https://github.com/Random2079/Portfolio/issues)
