# Control for AutoCAD in ChatGPT and Codex

Control connects ChatGPT desktop and Codex to a live AutoCAD 2025, 2026, or 2027 session on the same machine. It supports macOS Apple Silicon and Windows x64. Install Node.js 18 or newer so the client can run `npx`.

## Install

Add the marketplace with the Codex CLI.

```sh
codex plugin marketplace add dimitrovakulenko/cad-control-chatgpt-plugin
```

- **ChatGPT desktop**. Restart the app, open **Plugins**, and install **Control for AutoCAD** from the **Control for AutoCAD** marketplace. Select the plugin in a local Work chat.
- **Codex CLI**. Run `codex plugin add cad-control@cad-control` and start a new local session.

Ask the plugin to list running AutoCAD instances. On first use, the npm launcher installs the Control AutoCAD bundle. If AutoCAD was already open, restart it to load the bundle and try again. When asked to sign in, run `CONTROLLOGIN` in AutoCAD and complete sign-in in your browser.
