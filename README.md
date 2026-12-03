# Zyabra

[English](README.md) · [Українська](README.uk.md) · [Русский](README.ru.md)

Zyabra is a self-hosted personal AI assistant for Telegram, Discord and the web. It keeps a shared conversation history across linked accounts, can take actions through tools, and lets the owner inspect what happened in a separate web console.

> This showcase contains documentation and screenshots. The assistant and the console are maintained separately.

![Zyabra owner console with connected platforms, scheduled tasks and recent actions](docs/screenshots/01-overview.png)

![A reminder request in the web chat, followed by the tool call in the run history](docs/reminder-walkthrough.gif)

*The recorded walkthrough uses a scripted reminder flow. The console UI is real. The response and the tool result are supplied by the demo.*

[Console reference](docs/SETTINGS.md) · [Screenshots](#screenshots) · [Architecture](#architecture)

## Highlights

- **One conversation across platforms.** Link Telegram and Discord accounts to a person to share their direct-message context. The owner can continue their conversation from the web console. Group conversations have their own context.
- **Tools with a visible trace.** Zyabra can search the web, inspect pages in a browser, work with files, generate images, and use platform tools for messages and media. Optional tools give the owner access to a terminal and a connected Mac. The console shows tool calls, arguments, results and errors. The owner can also run tools from the catalog.
- **Tasks and event rules.** Schedule a reminder, run a task at a specified time or react to an incoming message or a Mac power event. The console shows schedules, delivery targets and run history.
- **Voice and screen sharing.** Zyabra can talk and listen in Telegram and Discord calls, transcribe audio and recognize enrolled voices. In Discord it can analyze a Go Live stream, answer questions about the screen and give occasional comments when enabled. The owner controls access and viewing time.
- **Memory and permissions.** Linked accounts, notes, dossiers, standing instructions and tool permissions are manageable from the console. The application checks roles and grants when a tool runs. Some actions require a confirmation code.
- **Device activity.** The Mac journal shows events from connected devices such as app switches, media playback, sleep and battery changes. The iPhone map shows timestamped samples with accuracy radii, saved places and an optional public transit layer.

## Screenshots

| Conversation and execution | Automation |
| --- | --- |
| [![Unified chat](docs/screenshots/02-chat.png)](docs/screenshots/02-chat.png) | [![Scheduled tasks](docs/screenshots/04-schedule.png)](docs/screenshots/04-schedule.png) |
| Telegram, Discord and web messages in the owner's conversation · [Run details](docs/screenshots/03-run.png) | Tasks with time and delivery target · [Event rules](docs/screenshots/05-events.png) |

| Voice and Discord | Device activity |
| --- | --- |
| [![Voice settings and speaker profiles](docs/screenshots/10-voice.png)](docs/screenshots/10-voice.png) | [![iPhone map and position timeline](docs/screenshots/13-iphone-map.png)](docs/screenshots/13-iphone-map.png) |
| Voice settings and profiles · [Discord Go Live](docs/screenshots/11-discord-go-live.png) | Fictional position samples and transit layer · [Mac journal](docs/screenshots/12-mac-journal.png) |

<details>
<summary>People, access, tools and mobile chat</summary>

| People and access | Tools and chat |
| --- | --- |
| [People and dossiers](docs/screenshots/06-people.png) | [Tool catalog](docs/screenshots/09-tools.png) |
| [Standing instructions](docs/screenshots/07-instructions.png) | [Browser diagnostics](docs/screenshots/18-browser.png) |
| [Tool grants](docs/screenshots/08-permissions.png) | [Files](docs/screenshots/19-files.png) · [Mobile chat](docs/screenshots/20-mobile-chat.png) |

</details>

## Architecture

```mermaid
flowchart LR
    TG[Telegram adapter] --> CORE[Python core]
    DS[Discord adapter] --> CORE
    UI[React owner console] --> API[Starlette API]
    API --> CORE
    CORE --> PG[(PostgreSQL)]
    CORE --> LLM[Model providers]
    CORE --> TOOLS[Tool registry]
    TOOLS --> MCP[MCP servers and plugins]
```

- Telegram and Discord run in separate processes with the same core. A local bridge connects the adapters. PostgreSQL stores conversation and operational state.
- Platform events flow through a dispatcher into per-conversation turns. The model receives the conversation context and the tools appropriate for the request. The registry checks permissions and records tool calls in the audit history.
- The owner console is a separate React frontend. Its server authenticates the owner through Tailscale and proxies requests to the core API.

| Area | Stack |
| --- | --- |
| Core and API | Python, asyncio, Starlette, Pydantic |
| Conversation adapters | Telethon and a Discord adapter |
| Console and map | React, TypeScript, Vite, Leaflet, Protomaps |
| Storage and operation | PostgreSQL, Docker Compose, systemd, Tailscale |
| Integrations | OpenAI-compatible model APIs, MCP, Whisper, Silero, SpeechBrain, ComfyUI |

## Demo data

The Russian-language UI is the interface used by the assistant. The conversations, participants, accounts, run history, voice profile counts, and device events shown here are sample data. The iPhone track, street grid and transit lines are illustrative. No live integrations are involved in the capture.

---

© 2026 Yaroslav Andrieiev. All rights reserved.
