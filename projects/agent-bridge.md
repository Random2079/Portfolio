# Agent Bridge

[Русская версия](agent-bridge.ru.md) · [Home](../README.md)

**Repository:** [`ChatGPT_Cursor_Bridge`](https://github.com/Random2079/ChatGPT_Cursor_Bridge) · Private — access required  
**Stack:** Python, React desktop UI, Chrome extension, native messaging, coding-agent CLIs  
**Status:** Personal tool under active development. Core routing, parallel execution and return delivery work in daily use; some edge cases around background delivery and chat rebinding are still being refined.

## Problem

Copying prompts and results between a browser chat and local coding agents breaks focus. Manual paste does not scale when several executors need queueing, cancellation and a reliable return path.

## Solution

A local **multi-executor bridge**: capture a task from the browser extension (or Bridge UI), route it to a registered executor, run **parallel lanes** with per-agent queues, show **live task activity** in the compact panel, and **automatically return** the result to the pinned chat when return delivery is armed. Uncertain outcomes are not blindly retried.

## Architecture

```mermaid
flowchart LR
  gpt[Browser chat + extension] --> bridge[Local Bridge UI and Python core]
  bridge --> hub[Task queue / MultiAgent hub]
  hub --> cli[CursorCLI ACP]
  hub --> codex[Codex CLI]
  hub --> ide[Cursor IDE CDP]
  hub --> workers[Optional local workers]
  cli --> bridge
  codex --> bridge
  ide --> bridge
  workers --> bridge
  bridge --> delivery[Return delivery to chat]
```

## Task lifecycle

| Stage | What happens |
| --- | --- |
| Capture | Extension or UI records a command into the bridge |
| Route | Alias / target selects an executor lane |
| Queue | Per-agent FIFO while busy; configurable parallel limit across lanes |
| Running | Executor session runs; UI shows live activity for busy agents |
| Deliver | Result returns through the bridge when auto-return is armed; delivery is acknowledged |
| Cancel / stop | Explicit stop ends in-progress work for the selected lane |
| Uncertain result | Unclear failures are not auto-replayed |

## Main capabilities

- Separation of capture, multi-agent routing, execution and return delivery  
- **Parallel executors** with independent lanes (busy / queue / stop) and a configurable parallel limit  
- Per-agent **task queues** so new work can wait without blocking other lanes  
- **Live activity** in the Home / Tasks UI (project, latest real action, elapsed time) from the existing activity stream  
- **Automatic return** of completed results to the pinned ChatGPT chat (armed separately from automatic send)  
- CursorCLI via ACP, Codex CLI, Cursor IDE (CDP) and optional local workers  
- Duplicate protection, stop controls and delivery acknowledgements  
- Compact TransferMini-style UI for day-to-day dispatch without relying on global hotkeys for the extension delivery path  

## Personal contribution

| Area | Role |
| --- | --- |
| Direction & requirements | Safe task loop: one permission at a time; no silent retry of uncertain results |
| Architecture | Extension → hub/queue → multiple executors → return delivery |
| Agent management | Operating Bridge to dispatch and supervise coding agents |
| Acceptance | End-to-end checks of routing, return delivery and stop behaviour |
| Defect finding | Delivery, capture and permission edge cases on real runs |

## Demonstration

[![Agent Bridge preview](../demos/agent-bridge-preview.gif)](../demos/agent-bridge-demo.mp4)

Full video: [agent-bridge-demo.mp4](../demos/agent-bridge-demo.mp4) (~30 s)  
Index: [demos/](../demos/README.md)

## Notes

Private source, live chat sessions and working configs are not published here.
