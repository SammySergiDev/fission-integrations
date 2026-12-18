---
name: fission
description: Add or verify Fission product analytics in an Electron, Overwolf or Tauri desktop app. Use when the developer requests desktop telemetry, sessions, feature adoption, updates or crash rates with Fission.
---

# Add Fission to a desktop app

Work in the desktop package. Inspect its entry points, lockfile, existing trackers and consent UI first. Extend a working integration in place. Ask before replacing a provider, sending production events or changing consent defaults.

## Choose the owner of the session

- **Electron 28+** — initialize `initElectronAnalytics({ app, BrowserWindow, apiKey })` from `@fissiongg/sdk/electron` once in main, before readiness. It starts sessions, detects process crashes and flushes on quit. Connect an existing updater with `trackAutoUpdater`. Use the preload bridge for renderers. [Electron guide](https://docs.fission.gg/quickstart/electron.md)
- **Overwolf native** — use `createBrowserAnalytics` in the background window, the version from the manifest, `startSession()` and `attachOverwolfTracking`. Dispose listeners on teardown. [Overwolf guide](https://docs.fission.gg/quickstart/overwolf.md)
- **Overwolf Electron** — own the client in main. Forward window events over the narrow preload bridge and attach Overwolf tracking in the window. [Overwolf Electron guide](https://docs.fission.gg/quickstart/ow-electron.md)
- **Tauri 2.13+** — use the Rust plugin in the existing builder and add `fission:default` to the right capability. Keep the key in Rust. The webview uses `createTauriAnalytics({})` from `@fissiongg/sdk/tauri`. [Tauri guide](https://docs.fission.gg/quickstart/tauri.md)
- **Standalone desktop renderer** — use `@fissiongg/sdk/browser` only if there is no main-process bridge. [Renderer guide](https://docs.fission.gg/quickstart/browser.md)

If the owner is unclear, ask. Avoid initializing a second session in a renderer.

## Install and configure

1. Use the existing package manager. For npm run `npm install @fissiongg/sdk@0.3.2`. For pnpm, Yarn or Bun use `add @fissiongg/sdk@0.3.2`. Keep the lockfile. If npm is unavailable, verify [the SDK archive](https://fission.gg/downloads/fissiongg-sdk-0.3.2.tgz) against the [download manifest](https://fission.gg/downloads/manifest.json) and install that exact archive.
2. For Tauri also add `@tauri-apps/api@^2` if missing. Run `cargo add --manifest-path src-tauri/Cargo.toml tauri-plugin-fission@0.1.2`. If crates.io is unavailable, verify [the plugin archive](https://fission.gg/downloads/tauri-plugin-fission-0.1.2.zip) against the download manifest. Extract under `vendor/` at the project root and use `cargo add --manifest-path src-tauri/Cargo.toml --path vendor/tauri-plugin-fission`. Preserve existing plugins and capabilities.
3. Use the developer's per-app SDK ingest token via `FISSION_API_KEY` in their environment or build configuration. Never print, paste into chat or commit a real token. Do not use an organization read token, OAuth token or app UUID. A packaged app cannot rely on a developer shell. Use its existing runtime or build configuration. Desktop binaries can expose embedded keys, so use separate keys for development and production.
4. Skip initialization when the key is missing. The developer can create the app at [Fission](https://app.fission.gg/signup) and set the key locally. Do not rotate a key to complete setup.
5. Respect the app's analytics choice before starting a session. If opt-in is needed, [default all categories to denied](https://docs.fission.gg/guide/privacy.md) before initialization. In Tauri set `.require_consent()` on the Rust builder before `.build()`. Verify that no product events are recorded before permission or replayed after withdrawal. Propagate withdrawal and avoid collecting emails, filenames, free text or tokens. Leave click and exception capture off unless requested. See [consent and setup](https://docs.fission.gg/guide/integration.md).
6. Add one meaningful product action at its success boundary, such as `export.completed`. Use short stable names and bounded properties. The [event catalog](https://docs.fission.gg/guide/signals.md) covers automatic events.

## Verify and report

Run `npx --no-install fission doctor --strict --json` or the equivalent local package binary. It tests the installed SDK offline. It cannot prove the app is wired, validate a token or confirm delivery. Run the host's typecheck, tests and build. Check that opting out prevents collection.

For a synthetic delivery check, get explicit permission first. Confirm `FISSION_API_KEY` belongs to a dedicated development app. Explain that one synthetic session start and one `fission.setup_verified` event will appear in its analytics and count toward usage. Only then run `npx --no-install fission doctor --strict --json --send-development-event` once. Never run this automatically or against production.

`accepted` means the API accepted both records. To confirm visibility, use OAuth MCP `analytics_verify_setup` with the development `appId` from `analytics_list_apps` and the returned `eventId`. Recheck that ID if processing takes time. For command-line verification, the developer can set `FISSION_APP_ID` and `FISSION_READ_TOKEN` in a separate trusted terminal before the authorized check. Keep read credentials out of the app, its environment files, builds and chat. Even when `liveVerified` is true, test the actual app separately.

Electron suppresses unpackaged builds by default. Gate `sendInDevelopment` on `process.env.FISSION_SEND_DEV === '1'` and set the flag only for an authorized local test. With permission and a development key, run the app, trigger the action and confirm it in [Events](https://app.fission.gg/app/events). Distinguish a local recording, a dashboard test and a real desktop event. If you cannot observe delivery, leave live verification pending. Report changed files, what gets collected and the checks performed. Use [troubleshooting](https://docs.fission.gg/guide/troubleshooting.md) for a missing event.

For analytics questions, connect the hosted [MCP server](https://app.fission.gg/mcp) through OAuth with the developer's approval. Use `analytics_list_apps` to resolve the public app ID. Prefer aggregate tools and avoid copying raw user data into a conversation. [MCP guide](https://docs.fission.gg/guide/mcp.md)
