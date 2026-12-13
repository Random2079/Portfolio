# AI-assisted разработка ПО и автоматизация

Личная витрина на GitHub: **работающие программные продукты** — Python-бэкенды, десктопная автоматизация, маршрутизация агентов и текстовые конвейеры.

Программирование изучаю около двух лет. Определяю направление продукта, требования и при необходимости архитектуру, управляю ИИ-агентами и принимаю результат. Написание основной части кода делегируется ИИ. Это личные инструменты, а не коммерческая заказная разработка.

[English version](README.md)

## Фокус

- Работающие продукты, которые можно описать, запустить локально и показать  
- Автоматизация повторяющихся сценариев (сбор, очереди, доставка, обработка текста)  
- Архитектура с понятными границами компонентов  
- Управление ИИ-агентами: постановка, маршрутизация, отмена, приёмка и поиск дефектов  

## Выбранные проекты

| Проект | Что это | Стек | Кейс |
| --- | --- | --- | --- |
| **Portfolio News** | Локальный утренний финансовый терминал: позиции, календарь, сделки, сбор новостей, REST API, React UI | Python, FastAPI, SQLite, React | [EN](projects/portfolio-news.md) · [RU](projects/portfolio-news.ru.md) |
| **Agent Bridge** | Мост с несколькими исполнителями: чат в браузере ↔ coding-агенты, параллельные полосы, очереди задач, живая активность и автоматический возврат результата | Python, React, Chrome extension, CLI | [EN](projects/agent-bridge.md) · [RU](projects/agent-bridge.ru.md) |
| **Cursor TTS** | Озвучка текста на Windows: клиент/демон, очередь воспроизведения, опциональный хук Cursor | Python, PyQt, AutoHotkey | [EN](projects/cursor-tts.md) · [RU](projects/cursor-tts.ru.md) |
| **SubRipper** | Извлечение субтитров, интерфейс Tide с видеофоном, музыкальной библиотекой и мини-плеером | Python, PySide6, yt-dlp | [EN](projects/subripper.md) · [RU](projects/subripper.ru.md) |

### Portfolio News

[![Обзор портфеля и ИИ-анализ](demos/portfolio-news-overview-ai.gif)](demos/Portfolio_News_Demo.mp4)

[![Фоновый сбор новостей и результат](demos/portfolio-news-collection.gif)](demos/Portfolio_News_Demo.mp4)

Полное видео: [Portfolio_News_Demo.mp4](demos/Portfolio_News_Demo.mp4)

### Agent Bridge

[![Превью Agent Bridge](demos/agent-bridge-preview.gif)](demos/agent-bridge-demo.mp4)

Полное видео: [agent-bridge-demo.mp4](demos/agent-bridge-demo.mp4) (~30 с)

### SubRipper

[![Превью SubRipper](demos/subripper-preview.gif)](demos/subripper-demo-clean.mp4)

[![Авто-плотность SubRipper](demos/subripper-auto-density.gif)](demos/subripper-auto-density.mp4)

Основной обзор (без Sign In / незагрузившегося плеера): [subripper-demo-clean.mp4](demos/subripper-demo-clean.mp4) (~11 с)  
Оригинальная полная запись сохранена: [subripper-demo.mp4](demos/subripper-demo.mp4) (~54 с)  
Сопутствующий клип авто-плотности: [subripper-auto-density.mp4](demos/subripper-auto-density.mp4) (~7 с)

### Cursor TTS

[![Демо Cursor TTS](demos/cursor-tts-demo.gif)](https://github.com/Random2079/Cursor-TTS/blob/main/docs/demo_151324.mp4)

Публичный исходник: [Cursor-TTS](https://github.com/Random2079/Cursor-TTS) · полное видео: [demo_151324.mp4](https://github.com/Random2079/Cursor-TTS/blob/main/docs/demo_151324.mp4) (~24 с)

Остальные репозитории разработки закрытые. Кейсы описывают архитектуру и поведение; ссылки на репозитории — для читателей с доступом.

## Сотрудничество

Для небольшой задачи пришлите: цель, пример входа, ожидаемый выход и критерии приёмки.

Контакт: [профиль GitHub](https://github.com/Random2079) или issue в этом репозитории.

## Структура репозитория

- [projects/](projects/) — двуязычные технические кейсы  
- [demos/](demos/) — общие демонстрационные материалы  
- [README.md](README.md) — английская главная  

Русская и английская версии содержат **одинаковые факты**.
