# workspacer-clock-plugin

A tiny example [workspacer](https://github.com/DJTouchette) plugin: a live clock
shown in a webview pane.

Install it from inside workspacer: command palette → **Install from GitHub…** →
`DJTouchette/workspacer-clock-plugin`.

## How it works

- `plugin.json` declares the sidecar (a static file server), the pane it injects,
  and a hotkey.
- `index.html` is the pane UI (served by the sidecar, framed as a webview).

A plugin is just: a `plugin.json` + a server that serves its UI. That's it.
