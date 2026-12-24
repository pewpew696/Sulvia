# Sulvia

Sulvia is a multi-account AI manager and group-discussion app. It keeps many
AI accounts signed in side by side on one phone, and lets them work together
in group chats instead of only answering one at a time.

## Features

- Many AI accounts in one app, each with its own isolated login session.
- One manually chosen icon per AI, a free alias name, and a per-group
  title shown beside the name (for example, "Hermes — Moderator").
- Group modes: **Parallel** (everyone answers at once), **Review**
  (sequential checking), **A2A Relay** (members tag each other in turn),
  and **Commander** (a chair assigns work and summarises).
- A2A tag triggers: when a member tags another member, that member gets a
  turn, with chain limits, dedupe, pacing, and a Stop control.
- Per-group schedule to open a discussion round at set times while the
  app is alive.
- Uniform English UI, purple Sulvia theme.
- No developer telemetry, no sponsor/lottery content, and no update
  checker pointing at another app.

## Hermes, Pally, and Instinct

External agents join groups through an OpenAI-compatible adapter:

- **Hermes** — via its OpenAI-compatible API.
- **Pally** — via its official MCP.
- **Instinct** — via a Gmail task rule handled by the adapter.

The adapter is reached at a fixed address
(`https://sulvia-vps.tail9c64cb.ts.net`, Tailscale Funnel), so presets do
not break when a temporary tunnel address changes. The adapter token is
configured in the app and on the server; it is never stored in this repo.

## Build

Requirements: Node.js 22+, Rust 1.85+, Go 1.25+, Android SDK with
NDK 26+, JDK 17.

```bash
npm ci
npm run tauri -- android init --ci --skip-targets-install
npm run tauri -- android build --apk --target aarch64 --ci
```

The GitHub Actions workflow **Build Sulvia** builds an unsigned Android
APK artifact. Release signing uses a fixed key kept outside this repo, so
updates install over the top and logins survive. The package ID is
intentionally unchanged from the upstream project for the same reason.

## Attribution and license

Sulvia is a fork of
[ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager)
by ldjx7, used under the Apache License 2.0. See [LICENSE](LICENSE).
Upstream copyright notices are retained as required by the license.
