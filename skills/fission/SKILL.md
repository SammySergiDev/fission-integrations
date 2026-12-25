---
name: fission
description: Add Fission to Electron, Tauri or Overwolf when someone asks to track a task, see if a feature gets used, or set up desktop analytics. Test locally first. Use fission-reports to read existing data.
---

# Track one task that matters

Start with what someone finishes in the app. For “Can I tell if people use exports?”, count one completed file write. A click, cancellation or failed save is not a completion.

1. If you cannot edit the project, ask the user to open the desktop project folder in a coding assistant. Offer the [chat example](https://fission.gg/agents#example) if they only want to try a report. Stop there. Never claim you installed anything.
2. Find the desktop package, its lockfile, entry point, consent settings and existing tracking. Use the repository to answer technical questions. If several targets or outcomes fit, ask one short question in the user’s words. Never inspect secret values.
3. Reuse a working integration and event names. If another analytics provider is present, add Fission beside it at the same success point and leave its events alone. Ask before replacing a provider or changing consent defaults. If persistent installation IDs are prohibited, stop and explain that Fission uses one.

## Install the published client

Use the app’s package manager. For npm run `npm install @fissiongg/sdk@0.5.2`. With pnpm, Yarn or Bun use `add @fissiongg/sdk@0.5.2`. A [direct download](https://fission.gg/downloads/fissiongg-sdk-0.5.2.tgz) is also available. Verify downloads against the [manifest](https://fission.gg/downloads/manifest.json).

Read the selected app’s SDK ingest key from the `FISSION_API_KEY` environment variable. Tauri needs it when Rust compiles. Show the developer [how to set it](https://docs.fission.gg/quickstart/index.md#set-your-key) in their own terminal. If it’s missing, skip initialization and point the developer to [app setup](https://app.fission.gg/signup). A packaged app cannot see a developer’s shell. In Electron, [add the key at build time](https://docs.fission.gg/quickstart/electron.md#packaged-key) through the existing build config, or name this as the next step. Keep credentials out of logs, source control and chat. Never ship read tokens. A key compiled into an app is recoverable.

## Choose one owner for the session

- [Electron 28+](https://docs.fission.gg/quickstart/electron.md) — initialize `initElectronAnalytics` from `@fissiongg/sdk/electron` once in main with `app`, `BrowserWindow` and `apiKey`. Register before readiness when consent allows. Use the preload bridge for renderer events. If the app stores its own choice, follow the [privacy guide](https://docs.fission.gg/guide/privacy.md) for delayed startup. Once collection is allowed, the SDK also records app, window and power events, sessions, version changes and [basic device details](https://docs.fission.gg/guide/auto-tracking.md). Set `autoTrack: false` if the developer wants fewer events.
- [Overwolf Electron](https://docs.fission.gg/quickstart/ow-electron.md) — keep the Electron main client. Use the narrow preload API for actions in windows. Record [overlay hotkeys in main](https://docs.fission.gg/quickstart/ow-electron.md#overlay-hotkey), in the `overlay.hotkeys.register` callback. Don’t use `attachOverwolfTracking` here. It needs the native Overwolf Client.
- [Native Overwolf](https://docs.fission.gg/quickstart/overwolf.md) — use `createBrowserAnalytics` from `@fissiongg/sdk/browser` in the background window. Read the manifest version, start one session, attach `attachOverwolfTracking` and dispose on teardown. For apps built on Electron, use the main process instead.
- [Standalone desktop renderer](https://docs.fission.gg/quickstart/browser.md) — when there’s no process bridge, use `createBrowserAnalytics` with the app version. Start one session after consent and close it on teardown.
- [Tauri 2.13+](https://docs.fission.gg/quickstart/tauri.md) — keep the key and session in Rust. Run `cargo add --manifest-path src-tauri/Cargo.toml tauri-plugin-fission@0.3.1` and add `@tauri-apps/api@^2` if missing. For a [source install](https://fission.gg/downloads/tauri-plugin-fission-0.3.1.zip) extract into `vendor/` first and follow the guide.

For a new Tauri integration, use `.require_consent().track_focus(false)` on the plugin builder. Scope permissions to trusted local webviews. Grant the event view `fission:allow-track` to send events with `createTauriAnalytics({})` from `@fissiongg/sdk/tauri`. Add `fission:allow-session-id` only to read the session ID. Reserve `fission:allow-set-consent` for the view with the consent control. An app with one window grants them all to that window. Reuse the guide’s [opt-in control](https://docs.fission.gg/quickstart/tauri.md#consent). For offline tests, set `.endpoint("http://127.0.0.1:4318")` on the Rust builder and remove it afterwards. Verify a saved choice before quitting. Retry failed withdrawals. If the app keeps its own preference, pass the complete choice to `.consent_override(choice)` before `.build()`, with `Consent::denied()` when it is missing. Upgrading an app from plugin 0.1.2 turns sharing off for existing installations until it [asks once more](https://docs.fission.gg/quickstart/tauri.md#upgrade), so tell the developer before changing the version.

## Check the user’s choice

Read the app’s [consent policy](https://docs.fission.gg/guide/privacy.md) before initialization. If the app has no consent setting, ask the developer whether people must opt in. Until they answer, keep collection off. In opt-in flows, start with `analytics`, `identify` and `diagnostics` all denied and wait for a grant. Recheck the current choice before startup, including any saved grant. Never assume a storage failure means consent. Honor withdrawal and test a restart.

Keep click tracking and browser error details (`autoCaptureErrors`) off unless requested. From SDK 0.4.0, browser error details need analytics and diagnostics permission. Keep them off in SDK 0.3.2, which checks analytics alone. Leave crash counts on in Electron and Tauri. They need analytics permission and contain no messages or stack traces. Tell the developer they are on and that `captureCrashes: false` in Electron or `.capture_crashes(false)` in Tauri turns them off. Use bounded properties without personal details, paths, filenames, tokens or free text.

Record one task with two events. Send the start when someone begins, before any save dialog, and the finish after the work succeeds. For exports use `export.started` and `export.completed` after a completed write, the pair new apps compare in Releases. If the start is unclear, record only the finish. Use the real build version and no custom properties by default. Ensure repeated callbacks cannot double-count one success. Tracking failures must never interrupt the task. Review the [automatic signals](https://docs.fission.gg/guide/signals.md) before adding more.

## Keep tests out of Production

Use [one app and one SDK key](https://docs.fission.gg/guide/environments.md), including on Free. Unlabeled events go to Production. Development events count toward usage. Consent applies in both environments.

- For Electron and Overwolf Electron, keep `sendInDevelopment` off by default. Use `process.env.FISSION_SEND_DEV === '1'` to enable it and set `environment: 'development'` for an approved unpackaged test only. Leave the flag unset. A shipped app using system Electron can report `app.isPackaged: false`. If that release needs `sendInDevelopment: true`, set `environment: 'production'`. An event’s own `env` wins and can split a session between reports.
- For Node, browser and native Overwolf, set `environment: 'development'` in the test build only. Nothing is detected or held back automatically, so leave the key out of builds that shouldn’t send. Don’t add `env` only to custom actions: automatic events would still reach Production.
- Since 0.3.0, the Tauri plugin labels `tauri dev` for Development. Every `tauri build`, even with `--debug`, stays in Production. For a packaged test, use `.environment("development")` on the Rust builder, not a webview setting.
- Before SDK 0.5.0 and plugin 0.3.0, browser and Tauri clients can’t label a whole session. Keep those tests local or offer the [upgrade](https://docs.fission.gg/guide/versioning.md#upgrade-0-5).

## Verify locally first

Run the local binary without a key, for example `npx --no-install fission doctor --strict --json`. It checks installation and offline recording. Run the app’s type check, tests and build. In Electron or Node, use the SDK’s recorder (`testMode: true` and `getRecordedEvents()`). Elsewhere use a local fake. Use it to test one success, failure and cancellation. Test withdrawal across a restart against a [local server](https://docs.fission.gg/guide/first-event.md#test-offline). Verify that a missing key and a denied choice prevent collection. Keep all tests offline even if an app key is configured.

Stop here by default. Tell the user what changed, how you tested it, what is still unknown and the single next thing to try. For example, “I added one export event and checked it locally. Delivery is still unverified. Next, open Setup in Fission.” Never claim a test you did not run.

## Only if the user wants a live check

1. **Ask for explicit permission before sending anything.** Explain the [setup check](https://docs.fission.gg/guide/first-event.md#development-check): two synthetic events (`session_start` and `fission.setup_verified`) count toward usage but never appear in reports. The CLI targets hosted Fission, not the app’s endpoint. Skip it for local endpoints.
2. After approval, confirm the offline check passed, one runtime was detected and the user configured `FISSION_API_KEY` for the intended app. Check `npx --no-install fission doctor --help`. Run **one** check only:
   - Run `npx --no-install fission doctor --live --json`. It needs only the SDK key. Require `stored: true`, `environment: "setup"` and `liveVerified: true` to confirm storage. Don’t request a read token. If storage is unconfirmed, don’t resend.
   - SDK 0.4.0 and earlier have no `--live` option. Run `npx --no-install fission doctor --strict --json --send-development-event` once. The SDK key alone can yield `accepted: true, liveVerified: false`. Acceptance isn’t storage. For CLI verification, the user must also set `FISSION_READ_TOKEN` and `FISSION_APP_ID` beforehand in a separate trusted terminal. Never request their values.
3. With read permission, use the [hosted MCP server](https://app.fission.gg/mcp) via OAuth. Use `analytics_list_apps` and `analytics_verify_setup` with the matching `appId` and returned `eventId`. Recheck that ID if pending. Without `eventId`, report the app’s [stage, environments and last setup check](https://docs.fission.gg/guide/mcp.md#verify-setup). Waiting means nothing stored. Connected can mean only a setup check. Live requires a session and matching action from a released build in Production. Missing evidence is unknown.
4. Ask separately before running the app with delivery enabled. With consent, set `FISSION_SEND_DEV=1` only for an approved, labeled unpackaged Electron run, then unset it. Confirm the action and version in [Events](https://app.fission.gg/app/events) under Development. Reports default to Production; pass `environment: "development"` to read labeled tests. Local MCP before 0.5.0 can’t select Development. Never manufacture an action to make an app Live.

Use the [troubleshooting guide](https://docs.fission.gg/guide/troubleshooting.md) if the real action is missing.
