**agentux-desktop** is everything AgentUX puts on the screen: the **cockpit** (`agentux-cockpit`, a Tauri 2 app with a React + TypeScript frontend), the **welcome wizard** inside it and its backend script **`agentux-setup`**, and the **desktop bundles** — the AgentUX defaults for COSMIC and KDE Plasma that the image bakes in.

For using AgentUX, see the [AgentUX wiki](https://github.com/agentux-os/agentux-os/wiki) ([The Cockpit](https://github.com/agentux-os/agentux-os/wiki/The-Cockpit), [Welcome Wizard](https://github.com/agentux-os/agentux-os/wiki/Welcome-Wizard), [Settings](https://github.com/agentux-os/agentux-os/wiki/Settings)). This wiki is for understanding and changing agentux-desktop.

| | |
|---|---|
| [[Architecture]] | How the cockpit is put together: the daemon client, the Tauri backend, mock mode |
| [[Cockpit Views\|Cockpit-Views]] | Each view and the daemon methods behind it |
| [[Welcome Wizard Internals\|Welcome-Wizard-Internals]] | The profile-first flow and how each step works |
| [[agentux-setup]] | The wizard's and the cockpit's backend script, subcommand by subcommand |
| [[Desktop Bundles\|Desktop-Bundles]] | `common/`, `cosmic/`, `plasma/` and how the image uses them |
| [[Help Mascot\|Help-Mascot]] | The penguin: tour, What's this?, Ask |
| [[Development]] | Running, testing, CI, releases, WebKitGTK caveats |
