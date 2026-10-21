The AgentUX penguin at the foot of the sidebar is the cockpit's help (ADR 0017). It knows AgentUX only; for COSMIC, Plasma or Linux in general it says so.

- **Guided tour**: offered once, on the first launch or when the wizard closes. A spotlight over the real UI (board, Waiting for you, approvals, bus, New run, projects, terminal handoff, status bar, theme). Restart it from the penguin's menu.
- **What's this?** (`Shift+F1`): click any outlined element for its explanation. Clicks do nothing else while the mode is on. Elements opt in with `{...help("key")}`; the text is in [`cockpit/src/helper/content.json`](https://github.com/agentux-os/agentux-desktop/blob/main/cockpit/src/helper/content.json). A test checks that every key used has an entry and every entry is used — **add an entry when you add a `help()` key**.
- **Ask** (`F1`): an offline BM25 search over the help entries and docs bundled at build time (`cockpit/src/helper/docs/`, refreshed with `node cockpit/scripts/sync-help-docs.mjs`).
- **Ask my agent** (optional, off by default): agentuxd's `helper.ask` runs one of the user's agents with no tools, files or bus, sending only the question, the matching passages and a one-line summary of the view.

Its settings (off, tour state, AI) live in the window's local storage.
