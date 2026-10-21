| View | Key | Component | Daemon methods |
|---|---|---|---|
| **Run board** | `B` | `RunBoard`, `LiveRail` | `runs.list`, `runs.get`, `runs.events`, events |
| **Run panel / session** | — | `SessionPanel`, `SessionEvents` | `sessions.list`, `sessions.prompt`, `runs.cancel` |
| **Terminal mode** | `T` | `TerminalView` (xterm.js) | `terminals.open` (`harness-tui` or a shell), `attach`, `write`, `resize`, `close` |
| **Approvals inbox** | `I` | `Inbox`, `RequestCard` | `requests.list`, `requests.approve` (`A`), `requests.deny` (`D`), answers `1`–`9` |
| **Agent bus** | `M` | `BusFeed`, `BusItem`, `BusComposer` | `bus.list`, `bus.post` |
| **New run** | `N` | `NewRunDialog` | `projects.register`, `harnesses.list`, `limits.list`, `runs.start`; **Clone a repository** → `agentux-setup clone` |
| **Agents** | `G` | `AgentsView` | `harnesses.list`, `harnesses.test`, `limits.list`, `limits.clear`; **Sign in** / **Update** → `agentux-setup signin` / `update-agent` |
| **Settings** | `,` | `SettingsView`, `AgentPrefsForm` | `preferences.get`, `preferences.set`; API keys → `agentux-setup key`; clone folder, theme, penguin |
| **Remote control** | — | `RemoteControl` | `agentux-setup node status`, `node pending`, `node confirm`/`reject`, `node enroll` |
| **Status bar** | — | `StatusBar`, `DaemonBanner` | the connection state, mock or real |

Notes:

- **Usage limits** show on the agent (until when) and in New run; a run waiting on a limit has a **Usage limit** request in the inbox with **Retry now**; **Limit lifted** calls `limits.clear`.
- **Agent preferences** edit `~/.config/agentux/agents.yaml` through agentuxd: order, an agent and model per role, fallback at a limit, the stalled-agent minutes, notifications. Saving sends the whole file; the daemon validates it.
- **Remote control** shows whether this machine is enrolled with Command, to which instance and organization, and the commands the node policy held for the user to confirm or reject.
- `?` lists every shortcut. While a terminal has the keyboard, shortcuts are off; `Shift+Esc` or `Ctrl+]` gives it back.
