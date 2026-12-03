# Zyabra owner console

[Back to overview](../README.md) · [Українська](SETTINGS.uk.md) · [Русский](SETTINGS.ru.md)

The reference follows the console's navigation. Screenshots use the Russian interface and sample data.

## Chat, tools and the run history

| Screen | What you can do |
| --- | --- |
| [Overview](screenshots/01-overview.png) | See which platforms are connected, recent tool calls, active turns and upcoming tasks. |
| [Chat](screenshots/02-chat.png) · [Mobile chat](screenshots/20-mobile-chat.png) | Continue the owner's conversation, search its history, attach files, dictate a message or play a reply aloud. |
| [Run details](screenshots/03-run.png) | Inspect the request, its tool calls, their durations and results, and the final reply. The execution area also includes owner-initiated operations, tool audit and service logs. |
| [Tools](screenshots/09-tools.png) | Find tools by name or category, pin favorites and launch available actions through forms. Some operations ask for a confirmation code. |
| [Files](screenshots/19-files.png) | Find, preview or download attachments and generated files from the web chat. |
| [Browser](screenshots/18-browser.png) | Open a page in Zyabra's browser, connect to its desktop, and inspect its network requests, console and site data. |

## Automation

<details>
<summary>Scheduled tasks and event rules</summary>

- **Scheduled tasks** can run an assistant action at a specified time and send the result to a selected conversation. The console can cancel pending tasks and retry failed or interrupted runs.
- **Event rules** can act on chat messages or selected Mac events. The console can pause, resume or duplicate a rule.

[![Scheduled tasks](screenshots/04-schedule.png)](screenshots/04-schedule.png)

[Open event rules](screenshots/05-events.png)

</details>

## People, instructions and grants

<details>
<summary>People, access and conversation behavior</summary>

- **People** groups linked platform accounts and exposes dossiers, facts, private notes and messages to the owner.
- **Standing instructions** can apply to a role or person and can be scoped to a platform, group or chat.
- **Tool grants** list which person or audience can use a tool, where it applies and when it expires. Grants can be revoked in the console.
- **Chat modes** control how Zyabra responds in a group or channel.

[![Tool grants](screenshots/08-permissions.png)](screenshots/08-permissions.png)

[Open people](screenshots/06-people.png) · [Open standing instructions](screenshots/07-instructions.png)

</details>

## Voice and Discord Go Live

<details>
<summary>Speech, voice profiles and screen sharing</summary>

- **Voice** includes speech recognition settings, audio preview, microphone or file enrollment, speaker matching, and controls for storing or removing voice samples. Local Whisper and Silero are available as fallbacks. Voice matching does not grant account privileges.
- **Discord Go Live** shows the current viewing session and recent sessions. The panel sets an analysis model by role, controls audio transcription and comments, and manages viewing minutes and blocks.

[![Discord Go Live viewing and settings](screenshots/11-discord-go-live.png)](screenshots/11-discord-go-live.png)

[Open voice settings and profiles](screenshots/10-voice.png)

</details>

## Mac and iPhone

<details>
<summary>Mac event journal, iPhone map and saved places</summary>

- **Mac journal** filters recorded events by date, type and text. Recorded events can include application changes, media playback, sleep, wake and battery state.
- **iPhone map** shows a day or seven days, with time zone selection, position playback, accuracy radii, saved places and a switchable public transit layer. The map in the screenshot uses an illustrative basemap and fictional data.

[![iPhone map and timeline](screenshots/13-iphone-map.png)](screenshots/13-iphone-map.png)

[Open Mac journal](screenshots/12-mac-journal.png)

</details>

## Settings

| Tab | What it controls |
| --- | --- |
| [Models](screenshots/14-models.png) | Default model provider, routing by role and overrides for individual people. |
| [Live data](screenshots/21-live-data.png) | Weather and supported provider balances in context, with a preview of the block shown to the model. |
| [MCP](screenshots/15-mcp.png) | MCP connections and their tools, with reconnect and disconnect actions. |
| [Accounts](screenshots/16-vault.png) | The encrypted account vault and access to saved credentials or time-based codes. The screenshot contains one fictional entry. |
| [Platforms](screenshots/17-platforms.png) | Connected adapters, task time zone and shortcuts to group or channel behavior. |
