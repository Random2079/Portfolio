# Portfolio News

[Русская версия](portfolio-news.ru.md) · [Home](../README.md)

**Repository:** [`Portfolio_News_App`](https://github.com/Random2079/Portfolio_News_App) · Private — access required  
**Stack:** Python, FastAPI, SQLite, React (plus a lightweight fallback UI)  
**Status:** Personal local prototype. Not an investment advisory service and not a production trading product.

## Problem

A personal brokerage portfolio needs a morning review across positions, cashflow calendar, trades and news from several sources. Switching between sites and spreadsheets is slow and easy to interrupt.

## Solution

A local **financial morning terminal** (read-only): positions and day view, trades history, payment calendar, news collection linked to instruments, SQLite storage, REST API and React dashboard (vanilla UI remains as fallback).

## Architecture

```mermaid
flowchart LR
  broker[Broker snapshot read-only] --> terminal[Morning terminal UI]
  sources[News sources] --> collect[Collect and filter]
  collect --> db[(SQLite)]
  broker --> db
  db --> api[FastAPI]
  api --> ui[React dashboard]
  api --> poll[Poll job start / status / cancel]
  api --> ai[Optional AI classify / instrument review]
```

## Main capabilities

**Financial terminal**
- Positions grouped by asset class (stocks, funds, bonds) with privacy-masked amounts in demos  
- Day view and instrument card with market context  
- Trades history  
- Payment calendar (coupons / redemptions)  

**News and automation**
- Relational mapping between news items and instruments  
- Background source polling with diagnostics and coverage views  
- Optional AI classification / instrument-oriented review after items are stored  
- Confirmed API surface used by the UI:
  - `GET /api/news`, `GET /api/tickers`, `GET /api/coverage`
  - `GET /api/poll/status`, `POST /api/poll`, `POST /api/poll/cancel`

News item fields include: `id`, `ticker_id`, `title`, `url`, `source`, `published_at`, `created_at`, `notified`.

## Personal contribution

| Area | Role |
| --- | --- |
| Direction & requirements | Read-only morning terminal scope; news + portfolio views; not advice |
| Architecture | API + SQLite + UI split; poll job with cancel/status; optional AI after storage |
| Acceptance | Functional review of terminal tabs, feeds, coverage and poll diagnostics |
| Defect finding | Filter, coverage and poll edge cases during acceptance |

## Demonstration

[![Portfolio overview and AI analysis](../demos/portfolio-news-overview-ai.gif)](../demos/Portfolio_News_Demo.mp4)

[![Background news collection and result](../demos/portfolio-news-collection.gif)](../demos/Portfolio_News_Demo.mp4)

- Full video: [Portfolio_News_Demo.mp4](../demos/Portfolio_News_Demo.mp4)  
- Index: [demos/](../demos/README.md)

## Notes

Private source and live portfolio data are not published in this showcase repository.
