# Fission for coding agents

Add desktop analytics to an Electron, Tauri or Overwolf app, then use a connected agent to see which builds people run and how often they crash. You can install the setup instructions before creating an account.

[Setup guide](https://fission.gg/agents) · [MCP guide](https://docs.fission.gg/guide/mcp) · [Release example](https://docs.fission.gg/guide/release-report)

## Add analytics to a project

From the desktop project, install the [Fission skill](skills/fission/SKILL.md) with the [skills CLI](https://skills.sh/docs).

```sh
npx skills add SammySergiDev/fission-integrations --skill fission
```

Open the project in your coding agent and ask it to do one concrete task.

> Add Fission analytics to this app. Preserve our consent controls and track a successful export without filenames or personal data. Run the offline check and show me the changes. Ask before sending anything.

After installing `@fissiongg/sdk@0.3.2`, run `npx --no-install fission doctor --strict --json` in the desktop project. This checks the local SDK installation and recording without sending anything.

To [verify delivery](https://docs.fission.gg/guide/first-event), use a separate development app. Get approval before sending test data. With its SDK key in `FISSION_API_KEY`, adding `--send-development-event` sends a synthetic session start and a `fission.setup_verified` event. They count toward usage. Ask the connected agent to check the returned `eventId` using `analytics_verify_setup`. Then test the action in the real app. Keep credentials out of source control and chat.

## Ask about an existing app

The [reporting skill](skills/fission-reports/SKILL.md) helps interpret release data. Connect Fission with Streamable HTTP in an MCP client that supports OAuth.

```text
https://app.fission.gg/mcp
```

Sign in, review the client and choose an organization you own or administer. The hosted server has read-only access to that organization. Results can reach your agent’s model provider. Prefer aggregate reports and review your data-sharing settings before approving.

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

For connection issues, see [troubleshooting](https://docs.fission.gg/guide/mcp#troubleshoot-a-connection) or [contact Fission](https://fission.gg/contact). For clients that launch a local process, use `@fissiongg/mcp@0.3.2` with the [stdio guide](https://docs.fission.gg/guide/mcp#local). Keep the organization read token in the client's secret settings, separate from the app.

The integration files are [MIT licensed](LICENSE). Fission is a hosted service operated by A.C.N. 699 749 570 PTY LTD. [Privacy](https://fission.gg/privacy) · [Terms](https://fission.gg/terms)
