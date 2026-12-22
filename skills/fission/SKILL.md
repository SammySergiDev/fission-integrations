---
name: fission
description: Add Fission to Electron, Tauri or Overwolf when someone asks to track a task, see if a feature gets used, or set up desktop analytics. Test locally first. Use fission-reports to read existing data.
---

# Track one task that matters

Start with what someone finishes in the app. For “Can I tell if people use exports?”, count one completed file write. A click, cancellation or failed save is not a completion.

1. If you cannot edit the project, ask the user to open the desktop project folder in a coding assistant. Offer the [chat example](https://fission.gg/agents#example) if they only want to try a report. Stop there. Never claim you installed anything.
2. Find the desktop package, its lockfile, entry point, consent settings and existing tracking. Use the repository to answer technical questions. If several targets or outcomes fit, ask one short question in the user’s words. Never inspect secret values.
3. Reuse a working integration and event names. Ask before replacing a provider or changing consent defaults. If persistent installation IDs are prohibited, stop and explain that Fission uses one.

## Install the published client

Use the app’s package manager. For npm run `npm install @fissiongg/sdk@0.3.2`. With pnpm, Yarn or Bun use `add @fissiongg/sdk@0.3.2`. A [direct download](https://fission.gg/downloads/fissiongg-sdk-0.3.2.tgz) is also available. Verify downloads against the [manifest](https://fission.gg/downloads/manifest.json).

Read the selected app’s SDK ingest key via `FISSION_API_KEY` in the host’s configuration. If it’s missing, skip initialization and point the developer to [app setup](https://app.fission.gg/signup). Keep credentials out of logs, source control and chat. Never ship read tokens. A key compiled into an app is recoverable.

## Choose one owner for the session

- [Electron 28+](https://docs.fission.gg/quickstart/electron.md) — initialize `initElectronAnalytics` from `@fissiongg/sdk/electron` once in main with `app`, `BrowserWindow` and `apiKey`. Register before readiness when consent allows. Use the preload bridge for renderer events. Follow the [privacy guide](https://docs.fission.gg/guide/privacy.md) for delayed startup.
- [Overwolf Electron](https://docs.fission.gg/quickstart/ow-electron.md) — keep the Electron main client. Use the narrow preload API and `attachOverwolfTracking` in the Overwolf window.
- [Native Overwolf](https://docs.fission.gg/quickstart/overwolf.md) — use `createBrowserAnalytics` from `@fissiongg/sdk/browser` in the background window. Read the manifest version, start one session, attach `attachOverwolfTracking` and dispose on teardown. For apps built on Electron, use the main process instead.
- [Standalone desktop renderer](https://docs.fission.gg/quickstart/browser.md) — when there’s no process bridge, use `createBrowserAnalytics` with the app version. Start one session after consent and close it on teardown.
- [Tauri 2.13+](https://docs.fission.gg/quickstart/tauri.md) — keep the key and session in Rust. Run `cargo add --manifest-path src-tauri/Cargo.toml tauri-plugin-fission@0.1.2` and add `@tauri-apps/api@^2` if missing. For a [source install](https://fission.gg/downloads/tauri-plugin-fission-0.1.2.zip) extract into `vendor/` first and follow the guide.

For a new Tauri integration, use `.require_consent().track_focus(false).capture_crashes(false)` on the plugin builder. Scope permissions to trusted local webviews. Grant the event view `fission:allow-session-id` for the connection probe and `fission:allow-track` to send events with `createTauriAnalytics({})` from `@fissiongg/sdk/tauri`. Reserve `fission:allow-set-consent` for trusted settings. Verify a saved choice before quitting. Retry failed withdrawals. A stale grant can restart collection before the webview loads. If the app cannot confirm a saved withdrawal, skip plugin registration on restart until its own durable preference permits it.

## Check the user’s choice

Read the app’s [consent policy](https://docs.fission.gg/guide/privacy.md) before initialization. In opt-in flows, wait for a grant. Never assume a storage failure means consent. Honor withdrawal and test a restart. Keep optional click and exception capture off unless requested. Recheck the current choice before startup, including any saved grant. Use bounded properties without personal details, paths, filenames, tokens or free text.

Record one action, such as `project.exported` after a completed write. Use the real build version and no custom properties by default. Ensure repeated callbacks cannot double-count one success. Tracking failures must never interrupt the task. Review the [automatic signals](https://docs.fission.gg/guide/signals.md) before adding more.

## Verify locally first

Keep the Free app slot for the real build. The dashboard’s keyless preview works without creating an app or sending events. Skip development sends if there is no dedicated development app.

Run the local binary without a key, for example `npx --no-install fission doctor --strict --json`. It checks installation and offline recording. Run the app’s type check, tests and build. Use a local fake recorder to test one success, failure, cancellation and withdrawal across restart. Verify that a missing key and a denied choice prevent collection. Keep all tests offline even if an app key is configured.

Stop here by default. Tell the user what changed, how you tested it, what is still unknown and the single next thing to try. For example, “I added one export event and checked it locally. Delivery is still unverified. Next, open the setup checklist in Fission.” Never claim a test you did not run.

## Only if the user wants a live check

1. **Ask for explicit permission before sending a development event.** Confirm a dedicated development key. Explain that one synthetic session start and one `fission.setup_verified` event will appear and count toward usage. Only then run `npx --no-install fission doctor --strict --json --send-development-event` once. Never send it to production.
2. With approval, connect the [hosted MCP server](https://app.fission.gg/mcp) via OAuth and use `analytics_list_apps` and `analytics_verify_setup` with the returned `eventId` and matching `appId`. Recheck the same ID if pending. Queue acceptance alone cannot prove report visibility. Dashboard activity is app-wide. See [verification](https://docs.fission.gg/guide/mcp.md).
3. Get permission to run the actual app with the development key. Electron suppresses unpackaged sending by default. Gate `sendInDevelopment` on `process.env.FISSION_SEND_DEV === '1'`. Set `FISSION_SEND_DEV=1` only for this test, then unset it. Trigger the successful action and look for its name and version in [Events](https://app.fission.gg/app/events). Keep this check separate from the synthetic test.
4. A synthetic test can pass all five connection checks. With approval, read the actual app separately, without `eventId`. Check `realSessionVisible` and `realActionVisible` for the last 30 days. If either is missing or null, report it as unknown. Never send an event just to make a check pass.

Use the [troubleshooting guide](https://docs.fission.gg/guide/troubleshooting.md) if the real action is missing.
