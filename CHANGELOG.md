# Changelog

All notable changes to this plugin are listed here. Versions follow [Semantic Versioning](https://semver.org/) (x.y.z).

## [1.3.10] - 2026-12-02

### Changed

- When you stop Codex (esc on the Mac, or the stop button on the iPhone), the chat now says so, the same way as for Claude Code in 1.3.9. Codex writes a short note about the stop into its session log, which the relay used to drop; it now sends it with `note: "interrupted"`. Crook 1.13.0 and later show it as a short "Stopped" line

## [1.3.9] - 2026-12-01

### Changed

- When you stop Claude Code (esc on the Mac, or the stop button on the iPhone), the chat now says so. Claude Code writes "[Request interrupted by user]" in its transcript, and the relay used to drop that line, so the chat showed a tool call with no result and no sign that Claude had stopped. The relay now sends the line with `note: "interrupted"`. Crook 1.13.0 and later show it as a short "Stopped" line; older versions of the app show Claude's own text
- A message you write yourself that only starts with "[Request interrupted by user" is no longer hidden from the chat

## [1.3.8] - 2026-11-27

### Fixed

- Prompts sent to Gemini CLI from the iPhone no longer stay in Gemini's input box without being sent. Herdr's `agent.prompt` sometimes lost the Enter for Gemini (2 of 13 tries). The relay now types the text, waits 400 ms, then presses Enter (10 of 10 tries, including multi-line text)

## [1.3.7] - 2026-11-26

### Fixed

- The chat view no longer stays empty ("No conversation yet") for Claude Code running in background mode (`claude agents`). Claude starts a spare session ahead of time in the same pane, and that spare reported its own session to Herdr after the real one. The spare has no transcript yet, so the iPhone had nothing to read. When the reported session has no transcript and is a spare, the relay now reads the transcript of the live Claude session in the same Herdr pane

## [1.3.6] - 2026-11-26

### Fixed

- iPhones connected over Tailscale no longer drop every half minute when the Mac is busy. The relay checks `tailscale status` every 15 seconds; when the check timed out it treated Tailscale as stopped and closed its Tailscale listener. It now keeps the listener when it simply could not ask, and closes it only when Tailscale reports it is not running, or after about a minute of failed checks

## [1.3.5] - 2026-11-17

### Fixed

- Claude Code questions (AskUserQuestion) with several questions or multiple selection now stay visible as choices in the app. These use a different hint line ("Tab/Arrow keys to navigate") and the last review screen ("Review your answers") has none, so the 1.3.4 check missed them and the choices could disappear while Herdr reported the pane as done

### Added

- For such questions the relay also sends the list of questions at the top (answered or not) and which options are ticked, so a newer app can show them. Older apps keep showing the options as before

## [1.3.4] - 2026-11-17

### Fixed

- Claude Code questions (AskUserQuestion) now stay visible as choices in the app. Herdr sometimes reports such a pane as done (or switches between done and blocked) while the question is still on screen, so the choices appeared only now and then. The relay now checks the screen of agents Herdr reports as done or idle, and treats them as waiting for a reply when a question with "Enter to select · ↑/↓ to navigate" is showing

## [1.3.3] - 2026-11-17

### Fixed

- Claude Code questions (AskUserQuestion) with long option descriptions now show as choices in the app again. In the phone view the pane is narrow, so descriptions and the question wrap over several lines; the relay used to stop reading after the first wrapped line and found no choices

## [1.3.2] - 2026-11-16

### Fixed

- Switching the OpenCode model from the app works again with OpenCode 1.19. OpenCode now asks for a variant right after you pick a model it has no saved variant for; the relay picks the variant you chose in the app (or Default) instead of leaving that list open on the Mac

## [1.3.1] - 2026-11-16

### Fixed

- Opening a long conversation (Claude Code transcripts over 100 MB) no longer blocks the relay for a second or more every time. The relay now remembers each conversation it has read and only reads what was added, so reopening a chat is instant and other updates (status, notifications) are no longer delayed
- A transcript that is rewritten and becomes shorter is now sent again from the start instead of mixing old and new messages

## [1.3.0] - 2026-11-14

For the Crook for Herdr app 1.3.0.

### Added

- Optional reminder: if an agent is still waiting for your reply after the time you choose in the app (10 or 30 minutes), the Mac sends one more notification. Off by default. It follows the same rules as other notifications (muted workspaces, "only when away from the Mac", and devices that have the app open)

## [1.2.0] - 2026-11-13

For the Crook for Herdr app 1.2.0.

### Added

- Switch Hermes models from the iPhone
- "Update on Mac": the app can ask the Mac to run `herdr plugin update` in a new "Crook update" workspace (after you confirm), and shows why when the update can't run

### Fixed

- The relay server connection no longer gets stuck after a non-101 response (for example 429 or 503) until the relay restarts
- The Mac now gives up on a relay server handshake that never answers, and reconnects when pongs stop arriving
- Running `ensure` from a named Herdr session no longer restarts the main relay

## [1.1.0] - 2026-11-10

For the Crook for Herdr app 1.1.0.

### Added

- Notifications while the app is in the background, delivered through the Crook relay server. No Apple key is needed on your Mac
- Gemini CLI (with an API key), Pi and Hermes: conversation view, tool details, choices and usage. Hermes notifies you only when it's waiting for approval
- The relay tells the app which plugin version is running, so the app can ask you to update

### Fixed

- After `herdr plugin update` and a Herdr restart, the local relay now moves to the new plugin folder. Before, the launchd agent kept pointing at the old folder, which Herdr removes when it restarts
- Reinstalling the launchd agent now waits for the previous relay to stop, so the relay isn't left stopped
- The chat view no longer shows context summaries and background-task notices as if you had sent them

## [1.0.0] - 2026-11-08

First public release, for the Crook for Herdr app 1.0.0.

### Added

- Local relay on the Mac (launchd agent `jp.algorist.crook`) that the Crook app connects to over Tailscale, the same Wi‑Fi (end‑to‑end encrypted) or the Crook relay server (end‑to‑end encrypted)
- Pairing with a one‑time QR code (`prefix+m` in Herdr) that expires after 5 minutes
- Agent list with status, live terminal, chat view, one‑tap answers to prompts, voice and photo input, `@` file mentions
- Model and reasoning switching, usage (context, tokens, limits, cost) for Claude Code, Codex, OpenCode and GitHub Copilot CLI
- Commands: `status`, `devices`, `revoke`, `uninstall`, `statusline-install`

[1.1.0]: https://github.com/algorist-dev/herdr-crook/releases/tag/v1.1.0
[1.0.0]: https://github.com/algorist-dev/herdr-crook/releases/tag/v1.0.0
