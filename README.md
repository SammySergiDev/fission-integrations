# Fission for coding agents

Find out whether a feature gets used. Start with a question, try it on sample data and add one event to your desktop app when you’re ready.

## Try this with any AI chat

Paste the question below into your usual chat. You don't need to install anything or connect an account.

> Did exports drop today? These are fictional counts of completed exports. The last six full days, oldest first, had 6, 8, 7, 12, 11 and 15 exports. Today has 3 so far. Compare the last two finished days in plain language. Give me one next step. Use only the numbers here.

Yesterday had 15 exports, up from 11. You need a complete day before you can tell whether exports dropped. Each export is an action, and one person can export several times.

[See the sample](https://fission.gg/agents#example) · [Check an existing app](https://fission.gg/agents#check) · [Read the connection guide](https://docs.fission.gg/guide/mcp)

## Add analytics to a project

Open your project in a coding assistant. You can [copy one prompt](https://fission.gg/agents#first-action) to start. To keep the instructions available for your next session, install the [Fission skill](skills/fission/SKILL.md) with the [skills CLI](https://skills.sh/docs).

```sh
npx skills add SammySergiDev/fission-integrations --skill fission
```

Try a request like this. Replace “export” with something people finish in your app.

> Add Fission analytics to this app. Preserve our consent controls and track a successful export without filenames or personal data. Run the offline check and show me the changes. Ask before sending anything.

After installing `@fissiongg/sdk@0.5.2`, run `npx --no-install fission doctor --strict --json` in the desktop project. This checks the local SDK installation and recording without sending anything.

Use one app and one SDK key, even on Free. [Label test builds](https://docs.fission.gg/guide/environments) for Development. Unlabeled events go to Production. Stay offline until an approved launch.

To [verify delivery](https://docs.fission.gg/guide/first-event), get approval before sending test data. With the app’s SDK key in `FISSION_API_KEY`, run `npx --no-install fission doctor --live --json` once. It sends a synthetic session start and a `fission.setup_verified` event. They count toward usage but never appear in reports. `liveVerified: true` confirms storage. If it’s unconfirmed, don’t resend. Ask the connected agent to check the returned `eventId` using `analytics_verify_setup`. Then test the action in the real app. Keep credentials out of source control and chat.

## Ask about an existing app

The [reporting skill](skills/fission-reports/SKILL.md) helps interpret release data. Connect Fission with Streamable HTTP in an MCP client that supports OAuth.

```text
https://app.fission.gg/mcp
```

Sign in, review the client and choose an organization you own or administer. The hosted server has read-only access to that organization. Results can reach your agent’s model provider. Prefer aggregate reports and review your data-sharing settings before approving.

Start with a single question.

> Is Fission working? If I have several apps, ask which to check. Tell me what’s confirmed and what I should do next. Don’t send any events.

Once a real build has reported an action, try one of these.

> How many times did a file export finish each day this week? Check the exact event name first. Keep today separate. Tell me if there isn’t enough information.

> List my apps and let me pick one. Compare the last 14 days with the previous 14. Show sessions, share of sessions and crash-free rates by version. Flag small samples and missing data.

For a specific release, try this follow-up.

> Compare my latest release with its baseline using Release Intelligence. Include crash-free sessions, p95 startup time and update success where available. Show sample sizes alongside any regression.

You can remove access in [Fission Integrations](https://app.fission.gg/app/integrations). Installing a skill alone grants no reporting access.

## Install both skills and the connection

Choose the commands for your client. Skip this step if you already installed the individual skills and configured the server.

### Codex

```sh
codex plugin marketplace add SammySergiDev/fission-integrations
codex plugin add fission@fission-integrations
```

### Claude Code

```sh
claude plugin marketplace add SammySergiDev/fission-integrations
claude plugin install fission@fission-integrations
```

### GitHub Copilot CLI

```sh
copilot plugin marketplace add SammySergiDev/fission-integrations
copilot plugin install fission@fission-integrations
```

### Cursor and other MCP clients

Install the individual skills with `npx skills add SammySergiDev/fission-integrations`. For clients that use an `mcpServers` map, merge the [HTTP configuration](.mcp.json) with your existing settings. Keep your other servers intact. Restart the client and complete sign-in when prompted.

## Help and license

For connection issues, see [troubleshooting](https://docs.fission.gg/guide/mcp#troubleshoot-a-connection) or [contact Fission](https://fission.gg/contact). For clients that launch a local process, use `@fissiongg/mcp@0.5.2` with the [stdio guide](https://docs.fission.gg/guide/mcp#local). Keep the organization read token in the client's secret settings, separate from the app.

The integration files are [MIT licensed](LICENSE). Fission is a hosted service operated by A.C.N. 699 749 570 PTY LTD. [Privacy](https://fission.gg/privacy) · [Terms](https://fission.gg/terms)
